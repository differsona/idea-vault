# WF6: 작업 브리프 생성 SOP
**워크플로우 ID**: `idea_brief_on_demand`
**버전**: v2.2 | **최종 수정**: 2026-04-12

---

## 1. 개요

| 항목 | 내용 |
|------|------|
| **목적** | 요청 즉시 아이디어 브리프(요약 보고서)를 생성하여 Telegram으로 전송 |
| **트리거** | Telegram 메시지 `"브리프: {키워드/id}"` |
| **주 인터페이스** | Telegram (빠른 조회) + Open WebUI 딥링크 (상세 조회) |
| **검색 방식** | UUID → 직접 조회 / 키워드 → 시맨틱 검색 |
| **핵심 변경** | ★ v2.2: idea_events INSERT 추가, Open WebUI 딥링크 명시 |

---

## 2. 노드 흐름도

```
[Telegram Trigger: "브리프: {키워드/id}" 감지]
    │
    ▼
[Code Node: UUID인지 키워드인지 판단]
    │
    ├─ UUID ──→ [Supabase: idea + contents + versions(3) + ai_rounds(5) 직접 조회]
    │
    └─ 키워드 → [Supabase Func: search_ideas_semantic 호출 (상위 3개)]
    │
    ▼
[AI Agent: gpt-4o-mini — 브리프 생성]
    │
    ▼
[Telegram: 브리프 전송]
    │
    ▼
[Telegram: "더 상세히 보기: {webChatUrl}?mode=brief"]  ★ v2.2 명시
    │
    ▼
[Supabase: idea_events INSERT (brief_generated)]  ★ v2.2 명시
```

---

## 3. 노드별 상세 설명

### 3-1. Telegram Trigger
- **노드 타입**: Telegram Trigger (빨간색)
- **감지 조건**: 메시지가 `브리프:` 로 시작
- **입력 예시**:
  - `브리프: AI 구독 서비스`
  - `브리프: 3f2a1b4c-...` (UUID)

---

### 3-2. Code Node: UUID/키워드 판단
- **노드 타입**: Code (파란색)
- **역할**: 입력값이 UUID인지 키워드인지 분류

```javascript
const input = $json.message.text.replace(/^브리프:\s*/, '').trim();

// UUID v4 패턴
const uuidRegex = /^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/i;

return {
  input_type: uuidRegex.test(input) ? 'uuid' : 'keyword',
  query: input,
  chat_id: $json.message.chat.id
};
```

---

### 3-3A. Supabase: UUID 직접 조회
- **조건**: `input_type === 'uuid'`
- **노드 타입**: Supabase (보라색)
- **작업**: Execute Query
- **쿼리**:
```sql
SELECT
  i.*,
  c.problem, c.target_user, c.core_value, c.solution,
  c.differentiator, c.risks, c.open_questions, c.next_actions,
  (SELECT json_agg(v ORDER BY v.version_no DESC)
   FROM (SELECT * FROM idea_versions WHERE idea_id = i.id
         ORDER BY version_no DESC LIMIT 3) v) AS recent_versions,
  (SELECT json_agg(r ORDER BY r.created_at DESC)
   FROM (SELECT * FROM idea_ai_rounds WHERE idea_id = i.id
         ORDER BY created_at DESC LIMIT 5) r) AS ai_rounds
FROM ideas i
LEFT JOIN idea_contents c ON c.idea_id = i.id
WHERE i.id = '{{$json.query}}'
```

---

### 3-3B. Supabase Func: 시맨틱 검색
- **조건**: `input_type === 'keyword'`
- **노드 타입**: Supabase (보라색)
- **작업**: Execute Function
- **함수**: `search_ideas_semantic`

**과정**:
1. HTTP Request: Cohere API로 키워드 임베딩 생성
2. Supabase: `search_ideas_semantic(embedding, 3)` 호출
3. 유사도 상위 3개 아이디어 반환

```sql
-- 내부적으로 실행되는 함수
SELECT id, title, summary, tags, level, status,
  1 - (embedding <=> $1) AS similarity
FROM ideas
WHERE embedding IS NOT NULL
ORDER BY embedding <=> $1
LIMIT 3
```

---

### 3-4. AI Agent: gpt-4o-mini 브리프 생성
- **노드 타입**: AI Agent (초록색)
- **모델**: `gpt-4o-mini`
- **역할**: 조회된 아이디어 데이터를 구조화된 브리프로 요약

**프롬프트**:
```
다음 아이디어 데이터를 기반으로 간결한 브리프를 작성하세요.
Telegram 메시지용으로 간결하게, 마크다운 형식으로 작성하세요.

{idea_data}

다음 구조로 작성하세요:
## 핵심 요약
## 현재 상태
## 미해결 질문
## AI 검토 요점
## 다음 권장 액션
```

---

### 3-5. Telegram: 브리프 전송
- **노드 타입**: Telegram (노란색)
- **채팅 ID**: `{{$json.chat_id}}`
- **메시지 형식**:
```
📋 아이디어 브리프

📌 {title}  [{level}] [{status}]
🏷️ {tags}

## 핵심 요약
{summary}

## 현재 상태
{status_description}

## 미해결 질문
{open_questions}

## AI 검토 요점
{ai_summary}

## 다음 권장 액션
{next_actions}
```

---

### 3-6. Telegram: Open WebUI 딥링크 ★ v2.2
- **노드 타입**: Telegram (노란색)
- **메시지**:
```
🖥️ 더 상세히 보기:
{webChatUrl}?mode=brief

💬 AI와 이어서 대화하기:
{webChatUrl}?mode=expand
```

---

### 3-7. Supabase: idea_events INSERT ★ v2.2
- **테이블**: `idea_events`
- **매핑**:

| 컬럼 | 값 |
|------|----|
| `idea_id` | 조회된 아이디어 UUID |
| `event_type` | `brief_generated` |
| `actor` | `user` |
| `interface` | `telegram` |
| `detail` | `{ "query_type": "uuid/keyword", "query": "..." }` |

---

## 4. 검색 경로 비교

| 구분 | UUID 직접 조회 | 키워드 시맨틱 검색 |
|------|------------|----------------|
| **속도** | 빠름 | 보통 (임베딩 생성 필요) |
| **정확도** | 정확 (단일 아이디어) | 유사도 기반 상위 3개 |
| **사용 시점** | ID를 알 때 | 키워드·주제로 탐색 |
| **결과 수** | 1개 | 최대 3개 |

---

## 5. 브리프 형식 예시

```
📋 아이디어 브리프

📌 AI 기반 독서 추적 앱  [L2] [l2_ready]
🏷️ #ai #독서 #생산성

## 핵심 요약
독서 습관을 추적하고 AI가 다음 책을 추천해주는 앱

## 현재 상태
L2 구조화 완료, 승인 대기 중

## 미해결 질문
- 오프라인 독서 추적 방법?
- 수익 모델은?

## AI 검토 요점
DeepSeek: 실행 가능성 높음, 경쟁 많음
GPT-4o: 차별화 포인트 강화 필요

## 다음 권장 액션
1. 경쟁 서비스 분석
2. MVP 기능 정의
```

---

## 6. 오류 처리

| 오류 상황 | 처리 방법 |
|-----------|----------|
| 아이디어를 찾을 수 없음 | "해당 아이디어를 찾을 수 없습니다." 전송 |
| 임베딩 없는 아이디어 키워드 검색 | 텍스트 LIKE 검색으로 폴백 |
| AI Agent 타임아웃 | 원본 데이터를 요약 형태로 직접 전송 |

---

## 7. 환경 변수

| 변수 | 설명 |
|------|------|
| `TELEGRAM_BOT_TOKEN` | Telegram Bot 토큰 |
| `SUPABASE_URL` | Supabase 프로젝트 URL |
| `SUPABASE_KEY` | Supabase Service Role Key |
| `OPENAI_API_KEY` | OpenAI API 키 (gpt-4o-mini) |
| `COHERE_API_KEY` | Cohere API 키 (시맨틱 검색용 임베딩) |
| `DOMAIN` | Open WebUI 도메인 |
