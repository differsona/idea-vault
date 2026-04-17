# WF3: L3 고도화 — 병렬 AI 교차 검토 SOP
**워크플로우 ID**: `refine_l3_openwebui`
**버전**: v2.2.2 | **최종 수정**: 2026-04-14

> v2.2.1 변경 내용: 트리거 직후 `ideas UPDATE (status='refining')` 노드 추가
>
> v2.2.2 변경 내용: 잔여 정합성 수정 —
> ① 3-1 트리거 직후 idea_id 정규화 Code Node 추가 (Webhook·Telegram 양쪽 대응),
> ② 3-1b 조건 표현식 수정 (`$json.body.idea_id` → `$json.idea_id`),
> ③ 3-4 각 브랜치 `round_no` 계산 쿼리 및 공통 매핑 테이블 명시,
> ④ GPT-4o Agent 이후 `ideas UPDATE (status='l3_ready')` 노드 추가,
> ⑤ 3-7 `idea_events INSERT` > `idea_id` 참조 수정 (`$json.id`),
> ⑥ 3-9 Telegram 완료 메시지 n8n 표현식 명시,
> ⑦ 섹션 4 상태전이 `finalized` 경로 한계 주석 추가

---

## 1. 개요

| 항목 | 내용 |
|------|------|
| **목적** | 4개 AI 모델의 병렬 교차 검토로 아이디어를 L3 수준으로 고도화 |
| **트리거** | Open WebUI Webhook 또는 Telegram "고도화: {id}" |
| **주 인터페이스** | Open WebUI (주) + Telegram (승인) |
| **병렬 분기** | DeepSeek / GPT-4o / Gemini / Cohere RAG — 4개 동시 실행 |
| **핵심 변경** | ★ v2.2: Merge+Aggregate 노드 추가, idea_ai_rounds INSERT 위치 명확화 |

---

## 2. 노드 흐름도

```
[Webhook Trigger / Telegram Trigger: "고도화: {id}"]
    │
    ▼
[Supabase: ideas UPDATE (status='refining')]  ★ v2.2.1 추가
    │
    ▼
[Supabase: 전체 아이디어 데이터 조회 (L2 기준)]
    │
    ▼
[Code Node: 4개 AI용 프롬프트 생성]  ★ v2.2 명시
    │
    ├──────────────────────────────────────────────────┐
    ▼                  ▼                  ▼            ▼
[DeepSeek       [GPT-4o          [Gemini         [Cohere RAG
 Sub-WF]         Sub-WF]          Sub-WF]         Sub-WF]
 강점·약점·리스크  시장적합·실행가능  대안·개선방향    유사 아이디어 검색
    │                  │                  │            │
    ▼                  ▼                  ▼            ▼
[idea_ai_rounds INSERT] × 4  (각자 독립 저장)
    │
    ▼  (모두 완료 후)
[Merge + Aggregate: 4개 결과 통합]  ★ v2.2 추가
    │
    ▼
[AI Agent: GPT-4o — 종합 의견 생성]
    │
    ▼
[Supabase: ideas UPDATE (status='l3_ready')]  ★ v2.2.2 추가
    │
    ▼
[Supabase: idea_events INSERT (l3_review_completed)]
    │
    ├──→ [HTTP Request: Open WebUI 결과 스트리밍 주입]
    │
    └──→ [Telegram: L3 완료 알림 + 승인 요청]
```

---

## 3. 노드별 상세 설명

### 3-1. Trigger: Webhook 또는 Telegram
- **노드 타입**: Webhook Trigger (빨간색) 또는 Telegram Trigger (빨간색)
- **Webhook 엔드포인트**: `POST /webhook/idea-refine-l3`
- **Telegram 명령어**: `고도화: {idea_id}`

**수신 페이로드 (Webhook)**:
```json
{
  "idea_id": "uuid-here",
  "session_id": "openwebui-session-id"
}
```

---

### 3-1a. Code Node: idea_id 정규화 ★ v2.2.2 추가
- **노드 타입**: Code (파란색)
- **노드명**: `"Code: idea_id 정규화"`
- **역할**: Webhook과 Telegram 두 트리거 경로에서 `idea_id`를 통일된 형태로 추출

```javascript
// Webhook: $json.idea_id 직접 참조
// Telegram: $json.message.text = "고도화: {uuid}" 에서 파싱
const webhookId = $json.idea_id;
const text = $json.message?.text || '';
const telegramMatch = text.match(/^고도화:\s*([0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12})/i);

const idea_id = webhookId || (telegramMatch ? telegramMatch[1] : null);

if (!idea_id) throw new Error('idea_id를 추출할 수 없습니다.');

return {
  idea_id,
  session_id: $json.session_id || null
};
```

---

### 3-1b. Supabase: ideas UPDATE (status='refining') ★ v2.2.1 추가
- **노드 타입**: Supabase (보라색)
- **테이블**: `ideas`
- **작업**: UPDATE
- **노드명**: `"Supabase: ideas UPDATE (refining)"`
- **조건**: `id = {{$json.idea_id}}` (Code Node 3-1a 출력)
- **업데이트 필드**:

| 컬럼 | 값 |
|------|----|
| `status` | `refining` |
| `updated_at` | `{{new Date().toISOString()}}` |

> **추가 이유**: WF3가 시작되면 status가 `l2_ready` → `refining`으로 전이되어야 한다.
> 이 노드가 없으면 WF7 Open Loop 필터에서 L3 진행 중인 아이디어가 `l2_ready`로 표시되고,
> WF3 `idea_events`의 `from_status: refining`도 부정확해진다.

---

### 3-2. Supabase: 전체 아이디어 데이터 조회
- **노드 타입**: Supabase (보라색)
- **조회 대상**:
  - `ideas` 테이블 — 기본 정보
  - `idea_contents` — L2 구조화 내용
  - `idea_versions` — 전체 버전 이력
  - `idea_ai_rounds` — 기존 AI 검토 이력
- **조건**: `idea_id = {{$json.idea_id}}`

---

### 3-3. Code Node: 4개 AI용 프롬프트 생성 ★ v2.2
- **노드 타입**: Code (파란색)
- **역할**: 각 AI 모델의 검토 관점에 맞는 전용 프롬프트 생성

```javascript
const idea = $json.idea;
const contents = $json.contents;

const baseContext = `
아이디어 제목: ${idea.title}
요약: ${idea.summary}
문제: ${contents.problem}
대상 사용자: ${contents.target_user}
핵심 가치: ${contents.core_value}
해결 방식: ${contents.solution}
차별점: ${contents.differentiator}
리스크: ${contents.risks}
`;

return {
  idea_id: idea.id,
  prompts: {
    deepseek: `${baseContext}\n\n강점, 약점, 리스크를 상세히 분석해주세요.`,
    gpt4o: `${baseContext}\n\n시장 적합성과 실행 가능성을 평가해주세요.`,
    gemini: `${baseContext}\n\n대안 접근법과 개선 방향을 제안해주세요.`,
    cohere: `${baseContext}\n\n유사한 아이디어나 기존 솔루션과 비교 분석해주세요.`
  }
};
```

---

### 3-4. 병렬 브랜치: 4개 AI Sub-WF

각 브랜치는 Execute Sub-Workflow (분홍색)로 독립 실행된다.

> ⚠️ **`round_no` 계산**: `idea_ai_rounds` 테이블에 자동 증가 시퀀스가 없으므로,
> 각 브랜치 Sub-WF 내에서 아래 쿼리로 현재 최댓값을 구한 뒤 +1 하여 삽입한다.
> ```sql
> SELECT COALESCE(MAX(round_no), 0) + 1 AS next_round_no
> FROM idea_ai_rounds
> WHERE idea_id = '{{$json.idea_id}}'
> ```
> 이 쿼리 결과를 Code Node로 받아 `next_round_no`를 `idea_ai_rounds INSERT`에 전달한다.

**공통 `idea_ai_rounds INSERT` 매핑** (브랜치별로 `ai_source`·`prompt`만 다름):

| 컬럼 | 값 |
|------|----|
| `idea_id` | `{{$json.idea_id}}` (Code Node 3-3의 출력) |
| `round_no` | `{{$json.next_round_no}}` (위 쿼리 결과) |
| `ai_source` | 브랜치별 고정값 |
| `prompt` | 브랜치별 프롬프트 |
| `response` | AI Agent 응답 텍스트 |
| `interface` | `open_webui` |

#### Branch A: DeepSeek Sub-WF
- **AI**: DeepSeek (`deepseek-chat`)
- **분석 관점**: 강점, 약점, 리스크
- `ai_source = 'deepseek'`, `prompt = {{$json.prompts.deepseek}}`
- 공통 매핑 테이블 적용 (위 참조)

#### Branch B: GPT-4o Sub-WF
- **AI**: GPT-4o (`gpt-4o`)
- **분석 관점**: 시장 적합성, 실행 가능성
- `ai_source = 'gpt-4o'`, `prompt = {{$json.prompts.gpt4o}}`
- 공통 매핑 테이블 적용 (위 참조)

#### Branch C: Gemini Sub-WF
- **AI**: Gemini Pro
- **분석 관점**: 대안 접근법, 개선 방향
- `ai_source = 'gemini'`, `prompt = {{$json.prompts.gemini}}`
- 공통 매핑 테이블 적용 (위 참조)

#### Branch D: Cohere RAG Sub-WF
- **AI**: Cohere (RAG 기반)
- **분석 관점**: 유사 아이디어 검색 및 비교
- **과정**:
  1. Cohere Embed API로 쿼리 임베딩 생성
  2. Supabase `search_ideas_semantic` 함수 호출
  3. 유사 아이디어 상위 3개 반환
  4. 비교 분석 결과 생성
- `ai_source = 'cohere'`, `prompt = {{$json.prompts.cohere}}`
- 공통 매핑 테이블 적용 (위 참조)

---

### 3-5. Merge + Aggregate ★ v2.2 추가
- **노드 타입**: Merge + Code (파란색)
- **역할**: 4개 브랜치 결과가 모두 완료될 때까지 대기 후 통합
- **병합 모드**: Wait for All Branches
- **출력 형식**:
```json
{
  "idea_id": "...",
  "deepseek_result": "...",
  "gpt4o_result": "...",
  "gemini_result": "...",
  "cohere_result": "...",
  "all_results": [...]
}
```

---

### 3-6. AI Agent: GPT-4o 종합 의견 생성
- **노드 타입**: AI Agent (초록색)
- **모델**: `gpt-4o`
- **역할**: 4개 AI의 분석을 종합하여 최종 의견 생성

**프롬프트 구조**:
```
4개 AI의 검토 결과를 바탕으로 종합 의견을 작성하세요:

DeepSeek 분석: {deepseek_result}
GPT-4o 분석: {gpt4o_result}
Gemini 분석: {gemini_result}
Cohere RAG: {cohere_result}

다음 항목으로 정리해주세요:
1. 핵심 강점 (합의된 사항)
2. 주요 리스크 (공통 지적 사항)
3. 개선 방향 (가장 유용한 제안)
4. 최종 권고사항
```

---

### 3-6b. Supabase: ideas UPDATE (status='l3_ready') ★ v2.2.2 추가
- **노드 타입**: Supabase (보라색)
- **테이블**: `ideas`
- **작업**: UPDATE
- **노드명**: `"Supabase: ideas UPDATE (l3_ready)"`
- **조건**: `id = {{$node["Code: idea_id 정규화"].json.idea_id}}`
- **업데이트 필드**:

| 컬럼 | 값 |
|------|----|
| `status` | `l3_ready` |
| `level` | `L3` |
| `updated_at` | `{{new Date().toISOString()}}` |

> **추가 이유**: `idea_events`에 `to_status: l3_ready`를 기록해도 `ideas.status`는
> 자동으로 갱신되지 않는다. 이 노드가 없으면 WF7 Open Loop 조회 등에서
> 아이디어가 여전히 `refining` 상태로 보인다.
> 또한 이후 `idea_events INSERT`와 Telegram 노드가 이 노드의 응답(`ideas` 행)에서
> `$json.id`(아이디어 ID)와 `$json.title`을 참조할 수 있다.

---

### 3-7. Supabase: idea_events INSERT
- **테이블**: `idea_events`
- **매핑**:

| 컬럼 | 값 |
|------|----|
| `idea_id` | `{{$json.id}}` |
| `event_type` | `l3_review_completed` |
| `from_status` | `refining` |
| `to_status` | `l3_ready` |
| `actor` | `system` |
| `interface` | `open_webui` |
| `detail` | `{{$node["AI Agent: GPT-4o 종합 의견 생성"].json.output}}` |

> ⚠️ **참조 이유**: `ideas UPDATE (l3_ready)` 이후 `$json`은 Supabase가 반환한
> `ideas` 행으로 교체된다. PK 컬럼명은 `id`이므로 `{{$json.id}}`를 사용한다.
> GPT-4o Agent 출력은 `$json`에 없으므로 노드를 명시적으로 참조한다.

---

### 3-8. HTTP Request: Open WebUI 결과 주입
- **노드 타입**: HTTP Request (하늘색)
- **역할**: L3 교차 검토 결과를 Open WebUI 채팅 세션에 주입
- **메서드**: POST
- **URL**: `https://chat.{{$env.DOMAIN}}/api/chat/completions`

---

### 3-9. Telegram: L3 완료 알림
- **노드 타입**: Telegram (노란색)
- **메시지**:
```
🔬 L3 교차 검토 완료!

📌 아이디어: {{$node["Supabase: ideas UPDATE (l3_ready)"].json.title}}
✅ 검토 모델: DeepSeek / GPT-4o / Gemini / Cohere

Open WebUI에서 결과를 확인하세요:
🔗 https://chat.{{$env.DOMAIN}}/?idea_id={{$node["Supabase: ideas UPDATE (l3_ready)"].json.id}}&mode=l3_results

최종 확정:
👍 승인: {{$node["Supabase: ideas UPDATE (l3_ready)"].json.id}}
⏸️ 보류: {{$node["Supabase: ideas UPDATE (l3_ready)"].json.id}}
```

> ⚠️ **참조 이유**: Telegram 노드는 `idea_events INSERT` 이후의 분기에 위치하므로
> `$json`은 idea_events 행이다. `title`과 `id`는 `"Supabase: ideas UPDATE (l3_ready)"`
> 노드를 명시적으로 참조해야 한다. `webChatUrl`은 WF3에 생성 노드가 없으므로
> `$env.DOMAIN`으로 직접 구성한다.

---

## 4. 상태 전이

```
l2_ready → refining   [3-1b: ideas UPDATE (status='refining')]
refining → l3_ready   [3-6b: ideas UPDATE (status='l3_ready')]
l3_ready → finalized  [WF1 Switch: "승인: {id}" — ⚠️ 미구현, 아래 참조]
```

> ⚠️ **`finalized` 경로 미구현**: 현재 WF1 Switch는 `승인: {id}` 입력 시 status를
> 항상 `approved`로 SET한다. `l3_ready` 상태에서 승인하면 `finalized`로 이동해야 하지만,
> WF1에 현재 status 조회 후 분기하는 로직이 없다.
> **WF1 보완 필요**: Switch의 `승인:` 경로에서 현재 `ideas.status`를 조회하여
> `l3_ready`이면 `finalized`, 그 외이면 `approved`로 SET하도록 수정한다.

---

## 5. AI 역할 분담 요약

| AI | 역할 | 모델 |
|----|------|------|
| **DeepSeek** | 강점·약점·리스크 분석 | `deepseek-chat` |
| **GPT-4o** | 시장 적합성·실행 가능성 + 종합 의견 | `gpt-4o` |
| **Gemini Pro** | 대안 접근법·개선 방향 | `gemini-pro` |
| **Cohere** | 유사 아이디어 RAG 검색 | `embed-multilingual-v3.0` |

---

## 6. 오류 처리

| 오류 상황 | 처리 방법 |
|-----------|----------|
| 특정 AI 브랜치 실패 | 해당 브랜치 결과를 null로 처리, 나머지로 진행 |
| Merge 타임아웃 | 30분 후 완료된 결과만으로 진행 |
| Open WebUI 주입 실패 | Telegram으로 텍스트 직접 전송 |

---

## 7. 환경 변수

| 변수 | 설명 |
|------|------|
| `DEEPSEEK_API_KEY` | DeepSeek API 키 |
| `OPENAI_API_KEY` | OpenAI API 키 (GPT-4o) |
| `GOOGLE_API_KEY` | Google Gemini API 키 |
| `COHERE_API_KEY` | Cohere API 키 |
| `SUPABASE_URL` | Supabase 프로젝트 URL |
| `SUPABASE_KEY` | Supabase Service Role Key |
| `OPENWEBUI_API_KEY` | Open WebUI API 키 |
| `TELEGRAM_BOT_TOKEN` | Telegram Bot 토큰 |
