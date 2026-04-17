# WF5: 관계 자동 탐지 SOP
**워크플로우 ID**: `idea_relation_detector`
**버전**: v2.2 | **최종 수정**: 2026-04-12

---

## 1. 개요

| 항목 | 내용 |
|------|------|
| **목적** | 신규 아이디어와 기존 아이디어 간 관계(유사·확장·충돌 등)를 자동 탐지 |
| **트리거** | WF1에서 Execute Sub-Workflow 호출 |
| **주 인터페이스** | 시스템 내부 → Telegram 알림 |
| **핵심 원칙** | ★ v2.2: 반드시 독립 Sub-workflow로 분리 |
| **IF 노드 수** | 2개 (★ v2.2 명시) — 아이디어 수 충족 여부 / 관계 탐지 여부 |

---

## 2. 노드 흐름도

```
[Execute Sub-Workflow 호출]
  input: { idea_id }
    │
    ▼
[Supabase: 기존 ideas 목록 조회 (최근 90일)]
    │
    ▼
[IF: 기존 아이디어 5개 이상?]  ★ v2.2 IF 노드 1
    │ TRUE                              │ FALSE
    ▼                                   ▼
[AI Agent: DeepSeek 관계 탐지]        (종료 — 탐지 불필요)
  반환: { relations: [...] }
    │
    ▼
[IF: relations 비어있지 않음?]  ★ v2.2 IF 노드 2
    │ TRUE                              │ FALSE
    ▼                                   ▼
[Supabase: idea_relations INSERT]     (종료 — 관계 없음)
    │
    ▼
[Supabase: idea_events INSERT (relation_found)]
    │
    ▼
[Telegram: 관계 알림 메시지]
```

---

## 3. 노드별 상세 설명

### 3-1. 호출 인터페이스 (Sub-Workflow 진입점)
- **트리거 방식**: Execute Sub-Workflow 노드
- **입력 데이터**:
```json
{
  "idea_id": "uuid-of-new-idea"
}
```
- **호출 워크플로우**: WF1 (L1 수집 완료 직후)

---

### 3-2. Supabase: 기존 아이디어 목록 조회
- **노드 타입**: Supabase (보라색)
- **작업**: Execute Query
- **쿼리**:
```sql
SELECT id, title, summary, tags, level, status, embedding
FROM ideas
WHERE id != '{{$json.idea_id}}'
  AND created_at >= NOW() - INTERVAL '90 days'
  AND status NOT IN ('rejected')
ORDER BY created_at DESC
LIMIT 50
```
- **조건**: 현재 아이디어 제외, 최근 90일, 거부된 아이디어 제외

---

### 3-3. IF: 기존 아이디어 5개 이상 확인 ★ v2.2 IF 노드 1
- **노드 타입**: IF (파란색)
- **조건**: `{{$json.length}} >= 5`
- **TRUE**: AI Agent 관계 탐지로 진행
- **FALSE**: 워크플로우 종료 (아이디어 수 부족 — 비교 불가)

> 최소 5개 이상의 아이디어가 있어야 의미 있는 관계 탐지가 가능하다.

---

### 3-4. AI Agent: DeepSeek 관계 탐지
- **노드 타입**: AI Agent (초록색)
- **모델**: `deepseek-chat`
- **역할**: 신규 아이디어와 기존 아이디어 간 관계 분석

**시스템 프롬프트**:
```
당신은 아이디어 관계 분석 전문가입니다.
신규 아이디어와 기존 아이디어 목록을 비교하여
의미 있는 관계가 있으면 JSON 배열로 반환하세요.

관계 유형:
- child_of: 기존 아이디어의 하위 개념
- extends: 기존 아이디어를 확장
- conflicts_with: 기존 아이디어와 충돌/모순
- duplicate: 기존 아이디어와 중복
- depends_on: 기존 아이디어에 의존

반환 형식:
{
  "relations": [
    {
      "to_idea_id": "uuid",
      "type": "extends",
      "reason": "관계 설명"
    }
  ]
}
관계가 없으면: { "relations": [] }
```

**입력 구성**:
```javascript
const newIdea = `제목: ${$json.new_idea.title}\n요약: ${$json.new_idea.summary}`;
const existingIdeas = $json.existing_ideas.map(i =>
  `ID: ${i.id}\n제목: ${i.title}\n요약: ${i.summary}`
).join('\n---\n');
```

---

### 3-5. IF: 관계 존재 여부 확인 ★ v2.2 IF 노드 2
- **노드 타입**: IF (파란색)
- **조건**: `{{$json.relations.length}} > 0`
- **TRUE**: 관계 저장 및 알림으로 진행
- **FALSE**: 워크플로우 종료 (관계 없음 — 정상)

---

### 3-6. Supabase: idea_relations INSERT
- **노드 타입**: Supabase (보라색)
- **테이블**: `idea_relations`
- **작업**: INSERT (복수 레코드 — 관계 수만큼 반복)
- **매핑 필드**:

| 컬럼 | 값 |
|------|----|
| `from_idea_id` | `{{$json.idea_id}}` (신규 아이디어) |
| `to_idea_id` | `{{$item.to_idea_id}}` |
| `relation_type` | `{{$item.type}}` |
| `note` | `{{$item.reason}}` |
| `created_by` | `system` |

- **중복 방지**: UNIQUE(from_idea_id, to_idea_id, relation_type) — ON CONFLICT DO NOTHING

---

### 3-7. Supabase: idea_events INSERT
- **테이블**: `idea_events`
- **매핑**:

| 컬럼 | 값 |
|------|----|
| `idea_id` | `{{$json.idea_id}}` |
| `event_type` | `relation_found` |
| `actor` | `system` |
| `interface` | `system` |
| `detail` | `{{$json.relations}}` (JSONB) |

---

### 3-8. Telegram: 관계 알림 메시지
- **노드 타입**: Telegram (노란색)
- **메시지 형식**:
```
🔗 관련 아이디어 발견!

신규: {new_idea_title}
관계:
  ↔ {related_title_1} ({type_1})
  ↔ {related_title_2} ({type_2})

자세히 보기: {webChatUrl}?mode=relations
```

---

## 4. 관계 유형 정의

| 유형 | 설명 | 예시 |
|------|------|------|
| `child_of` | 상위 아이디어의 세부 구현 | "AI 챗봇 기능" → "AI 플랫폼" |
| `extends` | 기존 아이디어를 발전·확장 | "구독형 추가" → "기본 서비스" |
| `conflicts_with` | 방향성이 충돌 | "무료 서비스" vs "유료 서비스" |
| `duplicate` | 거의 동일한 아이디어 | 제목·요약이 매우 유사 |
| `depends_on` | 다른 아이디어 구현 필요 | "추천 시스템" depends_on "사용자 데이터" |

---

## 5. 조건 로직 요약

```
아이디어 수 < 5  →  탐지 스킵 (비용 절약)
아이디어 수 ≥ 5  →  DeepSeek 탐지 실행
관계 없음        →  조용히 종료
관계 있음        →  저장 + Telegram 알림
```

---

## 6. 오류 처리

| 오류 상황 | 처리 방법 |
|-----------|----------|
| AI Agent 응답 파싱 실패 | 관계 없음으로 처리, 오류 로그 |
| Supabase INSERT 중복 | ON CONFLICT DO NOTHING |
| AI 응답 형식 오류 | Fallback: `{ "relations": [] }` |

---

## 7. 환경 변수

| 변수 | 설명 |
|------|------|
| `DEEPSEEK_API_KEY` | DeepSeek API 키 |
| `SUPABASE_URL` | Supabase 프로젝트 URL |
| `SUPABASE_KEY` | Supabase Service Role Key |
| `TELEGRAM_BOT_TOKEN` | Telegram Bot 토큰 |
| `DOMAIN` | Open WebUI 도메인 |
