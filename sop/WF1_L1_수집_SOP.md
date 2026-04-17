# WF1: L1 단순 수집 SOP
**워크플로우 ID**: `intake_l1_telegram`
**버전**: v2.2 | **최종 수정**: 2026-04-12

---

## 1. 개요

| 항목 | 내용 |
|------|------|
| **목적** | Telegram으로 입력된 텍스트를 L1 아이디어로 자동 분류·저장 |
| **트리거** | Telegram 메시지 수신 |
| **주 인터페이스** | Telegram 전용 |
| **호출 Sub-WF** | WF4 (임베딩 저장), WF5 (관계 탐지) |
| **출력** | Supabase 저장 + Telegram 완료 메시지 + Open WebUI 딥링크 |

---

## 2. 노드 흐름도

```
[Telegram Trigger]
    │
    ▼
[IF: 텍스트가 있는가?]  ★ v2.2 명시
    │ TRUE
    ▼
[Switch Node: 명령어 분기]
    ├─ "승인: {id}"    → Supabase status UPDATE → Telegram 확인
    ├─ "보류: {id}"    → Supabase status='on_hold' → Telegram 확인
    ├─ "무시: {id}"    → Supabase status='rejected' → Telegram 확인
    ├─ "브리프: {키워드/id}" → WF6 호출
    ├─ "열린고리"      → WF7 호출
    └─ [기본] 새 아이디어
            │
            ▼
    [AI Agent: DeepSeek L1 분류]
            │
            ▼
    [Code Node: UUID + 딥링크 URL 생성]
            │
            ▼
    [Supabase: ideas INSERT]
            │
            ▼
    [Supabase: idea_events INSERT (created)]
            │
            ├──→ [Execute Sub-WF: WF5 관계 탐지]
            │
            └──→ [Execute Sub-WF: WF4 임베딩 저장]
                        │
                        ▼
            [Telegram: L1 완료 메시지 + 딥링크]

[Error Trigger] → [Telegram: 오류 알림]
```

---

## 3. 노드별 상세 설명

### 3-1. Telegram Trigger
- **노드 타입**: Telegram Trigger (빨간색)
- **역할**: Telegram Bot API로 들어오는 모든 메시지 수신
- **설정값**:
  - Bot Token: `{{$env.TELEGRAM_BOT_TOKEN}}`
  - Chat ID 필터: 개인 DM만 수신

---

### 3-2. IF: 텍스트 존재 확인 ★ v2.2 추가
- **노드 타입**: IF (파란색)
- **조건**: `{{$json.message.text}}` 존재하고 비어있지 않음
- **TRUE**: 다음 단계로 진행
- **FALSE**: 무시 (음성·사진 등 텍스트 외 입력 차단)

---

### 3-3. Switch Node: 명령어 분기
- **노드 타입**: Switch (파란색)
- **분기 규칙**:

| 조건 | 패턴 | 다음 단계 |
|------|------|----------|
| 승인 | `^승인:` | Supabase UPDATE → status=`approved` |
| 보류 | `^보류:` | Supabase UPDATE → status=`on_hold` |
| 무시 | `^무시:` | Supabase UPDATE → status=`rejected` |
| 브리프 | `^브리프:` | WF6 호출 |
| 열린고리 | `^열린고리$` | WF7 호출 |
| 기본 | (그 외 전체) | AI Agent로 진행 |

---

### 3-4. AI Agent: DeepSeek L1 분류
- **노드 타입**: AI Agent (초록색)
- **모델**: `deepseek-chat`
- **역할**: 입력 텍스트에서 아이디어 핵심 요소 추출
- **추출 필드**:
  - `title`: 아이디어 제목 (20자 이내)
  - `summary`: 한 줄 요약
  - `tags`: 관련 태그 배열 (최대 5개)
  - `confidence`: 구체성 점수 (1–5)
- **출력 형식**: Structured Output Parser 사용

**시스템 프롬프트 예시**:
```
당신은 아이디어 분류 전문가입니다.
입력된 텍스트에서 title, summary, tags, confidence를 추출하세요.
confidence는 아이디어의 구체성(1=매우 모호, 5=매우 구체적)입니다.
JSON 형식으로만 응답하세요.
```

---

### 3-5. Code Node: UUID + 딥링크 생성
- **노드 타입**: Code (파란색)
- **역할**: 아이디어 고유 ID 및 Open WebUI 딥링크 URL 생성

```javascript
const idea_id = $uuid();
const title = $json.title;
const webChatUrl = `https://chat.your-domain.com/?idea_id=${idea_id}&mode=expand`;

return {
  idea_id,
  title,
  summary: $json.summary,
  tags: $json.tags,
  confidence: $json.confidence,
  webChatUrl,
  source_channel: 'telegram',
  created_at: new Date().toISOString()
};
```

---

### 3-6. Supabase: ideas INSERT
- **노드 타입**: Supabase (보라색)
- **테이블**: `ideas`
- **작업**: INSERT
- **매핑 필드**:

| Supabase 컬럼 | 값 |
|---------------|----|
| `id` | `{{$json.idea_id}}` |
| `title` | `{{$json.title}}` |
| `summary` | `{{$json.summary}}` |
| `tags` | `{{$json.tags}}` |
| `confidence` | `{{$json.confidence}}` |
| `level` | `L1` |
| `status` | `inbox` |
| `source_channel` | `telegram` |

---

### 3-7. Supabase: idea_events INSERT
- **노드 타입**: Supabase (보라색)
- **테이블**: `idea_events`
- **작업**: INSERT
- **매핑 필드**:

| 컬럼 | 값 |
|------|----|
| `idea_id` | `{{$json.idea_id}}` |
| `event_type` | `created` |
| `to_status` | `inbox` |
| `actor` | `system` |
| `interface` | `telegram` |

---

### 3-8. Execute Sub-WF: WF5 관계 탐지
- **노드 타입**: Execute Sub-Workflow (분홍색)
- **대상**: WF5 (`idea_relation_detector`)
- **전달 데이터**: `idea_id`
- **실행 방식**: 비동기 (Fire-and-forget 가능)

---

### 3-9. Execute Sub-WF: WF4 임베딩 저장
- **노드 타입**: Execute Sub-Workflow (분홍색)
- **대상**: WF4 (`version_save_workflow`)
- **전달 데이터**: `idea_id`
- **실행 방식**: 비동기

---

### 3-10. Telegram: L1 완료 메시지 전송
- **노드 타입**: Telegram Send Message (노란색)
- **메시지 형식**:

```
✅ L1 정리 완료

📌 제목: {title}
📝 요약: {summary}
🏷️ 태그: {tags}
⭐ 구체성: {confidence}/5

🖥️ PC/태블릿에서 확장:
{webChatUrl}

또는: 보류: {idea_id}
```

---

## 4. 오류 처리

| 오류 상황 | 처리 방법 |
|-----------|----------|
| AI Agent 응답 실패 | Error Trigger → Telegram 오류 알림 |
| Supabase 연결 실패 | 재시도 3회 → 실패 시 Telegram 알림 |
| 텍스트 없음 (이미지/음성) | IF 노드에서 차단, 무시 |

---

## 5. 상태 전이

```
(없음) → ideas.status = 'inbox'  [L1 수집 완료]
```

---

## 6. 연관 워크플로우

| WF | 관계 |
|----|------|
| **WF4** | L1 완료 후 임베딩 저장 Sub-WF 호출 |
| **WF5** | L1 완료 후 관계 탐지 Sub-WF 호출 |
| **WF6** | "브리프:" 명령어 수신 시 호출 |
| **WF7** | "열린고리" 명령어 수신 시 호출 |

---

## 7. 환경 변수

| 변수 | 설명 |
|------|------|
| `TELEGRAM_BOT_TOKEN` | Telegram Bot API 토큰 |
| `SUPABASE_URL` | Supabase 프로젝트 URL |
| `SUPABASE_KEY` | Supabase Service Role Key |
| `DEEPSEEK_API_KEY` | DeepSeek API 키 |
| `DOMAIN` | Open WebUI 도메인 (예: `chat.your-domain.com`) |
