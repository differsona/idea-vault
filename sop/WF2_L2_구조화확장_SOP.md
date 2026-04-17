# WF2: L2 웹 채팅 연동 SOP
**워크플로우 ID**: `expand_l2_openwebui`
**버전**: v2.2.2 | **최종 수정**: 2026-04-14

> v2.2.1 변경 내용: Webhook A `ideas UPDATE (status='expanding')` 노드 추가, `updated_at` 수정,
> `idea_versions INSERT` 참조 수정, Sub-WF 전달 표현식 명시, Telegram 표현식 명시
>
> v2.2.2 변경 내용: 잔여 정합성 수정 —
> ① 3-B2 `idea_contents UPSERT` 동작을 위한 스키마 UNIQUE 제약 조건 명시,
> ② 3-B5 `from_status` 하드코딩 한계 주석 추가,
> ③ 섹션 4 상태전이 `organized` → `inbox` 수정 (WF1이 `inbox`로 SET하므로)

---

## 1. 개요

| 항목 | 내용 |
|------|------|
| **목적** | Open WebUI에서 AI와 대화하며 L1 아이디어를 L2 수준으로 구조화 확장 |
| **트리거** | Open WebUI에서 n8n Webhook 호출 (두 개의 엔드포인트) |
| **주 인터페이스** | Open WebUI (작업) + Telegram (승인) |
| **Webhook 수** | 2개 — Webhook A (로드), Webhook B (저장) |
| **호출 Sub-WF** | WF4 (임베딩 업데이트) ★ v2.2 추가 |

---

## 2. 노드 흐름도

### Webhook A — 아이디어 로드 (`/webhook/idea-load`)

```
[Webhook Trigger: POST /webhook/idea-load]
  payload: { idea_id, session_id }
    │
    ▼
[Supabase: 아이디어 전체 조회]
  (ideas + idea_contents + idea_versions 최근 3개)
    │
    ▼
[Supabase: ideas UPDATE (status='expanding')]  ★ v2.2.1 추가
  status = 'expanding', webui_session_id = session_id
    │
    ▼
[Code Node: System Prompt용 컨텍스트 JSON 생성]
    │
    ▼
[HTTP Request: Open WebUI API — System Prompt 주입]
  POST https://chat.{domain}/api/chat/completions
    │
    ▼
[Telegram: "🖥️ Open WebUI 세션 준비 완료. 확장을 시작하세요."]
```

---

### Webhook B — L2 저장 (`/webhook/idea-save-l2`)

```
[Webhook Trigger: POST /webhook/idea-save-l2]
  payload: { idea_id, content, model_used, session_id }
    │
    ▼
[Supabase: idea_contents UPSERT]
  elaborated_via = 'open_webui'
  model_used = payload.model_used
    │
    ▼
[Supabase: ideas UPDATE]
  status = 'l2_ready'
    │
    ▼
[Supabase: idea_versions INSERT]
    │
    ├──→ [Supabase: idea_events INSERT]  ★ v2.2 명시
    │     (status_changed, interface='open_webui')
    │
    ▼
[Execute Sub-WF: WF4 임베딩 업데이트]  ★ v2.2 추가
    │
    ▼
[Telegram: L2 완료 + 승인 요청]
```

---

## 3. 노드별 상세 설명

### Webhook A

#### 3-A1. Webhook Trigger: 아이디어 로드
- **노드 타입**: Webhook Trigger (빨간색)
- **엔드포인트**: `POST /webhook/idea-load`
- **인증**: Webhook Auth Token 사용

**수신 페이로드**:
```json
{
  "idea_id": "uuid-here",
  "session_id": "openwebui-session-id"
}
```

---

#### 3-A2. Supabase: 아이디어 전체 조회
- **노드 타입**: Supabase (보라색)
- **작업**: Execute Query (조인 쿼리)
- **쿼리 내용**:
  - `ideas` 테이블에서 해당 `idea_id` 레코드
  - `idea_contents` 테이블에서 연관 레코드
  - `idea_versions` 최근 3개 버전

---

#### 3-A2b. Supabase: ideas UPDATE (status='expanding') ★ v2.2.1 추가
- **노드 타입**: Supabase (보라색)
- **테이블**: `ideas`
- **작업**: UPDATE
- **조건**: `id = {{$json.id}}` (아이디어 전체 조회 응답의 `id`)
- **업데이트 필드**:

| 컬럼 | 값 |
|------|----|
| `status` | `expanding` |
| `webui_session_id` | `{{$node["Webhook Trigger: 아이디어 로드"].json.session_id}}` |
| `updated_at` | `{{new Date().toISOString()}}` |

> **추가 이유**: Webhook A에서 status를 `expanding`으로 SET하는 노드가 없으면
> Webhook B의 `idea_events INSERT` > `from_status: expanding` 값이 부정확해지고,
> WF7 Open Loop 필터에서 해당 아이디어가 잡히지 않는다.

---

#### 3-A3. Code Node: 컨텍스트 JSON 생성
- **노드 타입**: Code (파란색)
- **역할**: Open WebUI System Prompt에 주입할 컨텍스트 JSON 구성

```javascript
const idea = $json.idea;
const contents = $json.contents;
const versions = $json.versions;

const contextJson = {
  title: idea.title,
  level: idea.level,
  status: idea.status,
  summary: idea.summary,
  tags: idea.tags,
  contents: contents,
  recentVersions: versions
};

const systemPrompt = `당신은 아이디어 고도화 전문가입니다.
현재 작업 중인 아이디어:
- 제목: ${idea.title}
- 현재 레벨: ${idea.level}
- 요약: ${idea.summary}
- 현재 상태: ${idea.status}
- 지금까지의 내용: ${JSON.stringify(contents)}
L2 수준으로 이 아이디어를 함께 구체화해 주세요.`;

return { contextJson, systemPrompt, session_id: $json.session_id };
```

---

#### 3-A4. HTTP Request: Open WebUI API — System Prompt 주입
- **노드 타입**: HTTP Request (하늘색)
- **메서드**: POST
- **URL**: `https://chat.{{$env.DOMAIN}}/api/chat/completions`
- **헤더**:
  - `Authorization: Bearer {{$env.OPENWEBUI_API_KEY}}`
  - `Content-Type: application/json`
- **바디**:
```json
{
  "session_id": "{{$json.session_id}}",
  "system": "{{$json.systemPrompt}}"
}
```

---

#### 3-A5. Telegram: 세션 준비 알림
- **노드 타입**: Telegram (노란색)
- **메시지**:
```
🖥️ Open WebUI 세션 준비 완료.
아이디어 컨텍스트가 로드되었습니다.
확장을 시작하세요 → https://chat.{domain}
```

---

### Webhook B

#### 3-B1. Webhook Trigger: L2 저장
- **노드 타입**: Webhook Trigger (빨간색)
- **엔드포인트**: `POST /webhook/idea-save-l2`

**수신 페이로드**:
```json
{
  "idea_id": "uuid-here",
  "action": "save_l2",
  "content": {
    "problem": "...",
    "target_user": "...",
    "core_value": "...",
    "solution": "...",
    "differentiator": "...",
    "risks": "...",
    "open_questions": "...",
    "next_actions": "..."
  },
  "session_id": "openwebui-session-id",
  "model_used": "deepseek-chat"
}
```

---

#### 3-B2. Supabase: idea_contents UPSERT
- **노드 타입**: Supabase (보라색)
- **테이블**: `idea_contents`
- **작업**: UPSERT (idea_id 기준)
- **매핑 필드**:

| 컬럼 | 값 |
|------|----|
| `idea_id` | `{{$json.idea_id}}` |
| `problem` | `{{$json.content.problem}}` |
| `target_user` | `{{$json.content.target_user}}` |
| `core_value` | `{{$json.content.core_value}}` |
| `solution` | `{{$json.content.solution}}` |
| `differentiator` | `{{$json.content.differentiator}}` |
| `risks` | `{{$json.content.risks}}` |
| `open_questions` | `{{$json.content.open_questions}}` |
| `next_actions` | `{{$json.content.next_actions}}` |
| `elaborated_via` | `open_webui` |
| `model_used` | `{{$json.model_used}}` |

> ⚠️ **스키마 전제 조건**: UPSERT는 충돌 키가 있어야 동작한다.
> `idea_contents` 테이블에 아래 제약이 반드시 추가되어 있어야 한다.
> ```sql
> ALTER TABLE idea_contents ADD CONSTRAINT idea_contents_idea_id_unique UNIQUE (idea_id);
> ```
> 이 제약이 없으면 n8n UPSERT가 매번 새 행을 INSERT하여 동일 아이디어에 대해 중복 행이 생성된다.
> `$json`은 이 노드 실행 시점에 Webhook B 페이로드(`idea_id`, `content`, `model_used` 등)를 그대로 참조한다.

---

#### 3-B3. Supabase: ideas UPDATE
- **테이블**: `ideas`
- **조건**: `id = {{$json.idea_id}}`
- **업데이트 필드**:

| 컬럼 | 값 |
|------|----|
| `status` | `l2_ready` |
| `level` | `L2` |
| `webui_session_id` | `{{$node["Webhook Trigger: L2 저장"].json.session_id}}` |
| `updated_at` | `{{new Date().toISOString()}}` |

> ⚠️ `NOW()`는 SQL 함수로, n8n Supabase 노드의 매핑 필드에서 문자열로 처리되어 실제 실행되지 않는다.
> `{{new Date().toISOString()}}`을 사용하거나, DB에 `updated_at` 자동 갱신 트리거를 추가한다.
> **노드명 주의**: 이 노드를 `"Supabase: ideas UPDATE"`로 저장해야 이후 노드에서 참조 가능.

---

#### 3-B4. Supabase: idea_versions INSERT
- **테이블**: `idea_versions`
- **매핑**:

| 컬럼 | 값 |
|------|----|
| `idea_id` | `{{$json.id}}` |
| `version_no` | `{{$json.current_version + 1}}` |
| `content_snapshot` | `{{$node["Webhook Trigger: L2 저장"].json.content}}` (JSONB) |
| `change_reason` | `L2 구조화 완료 (Open WebUI)` |
| `interface_used` | `open_webui` |

> ⚠️ **참조 이유**: `ideas UPDATE` 이후 `$json`은 Supabase가 반환한 `ideas` 행으로 교체된다.
> `ideas` 테이블 PK는 `id`이므로 `idea_id`가 아닌 `{{$json.id}}`를 사용해야 한다.
> `version_no`는 Supabase 응답의 `current_version` 필드로 계산한다.
> `content`는 Webhook B 페이로드에서 가져와야 하므로 트리거 노드를 명시적으로 참조한다.

---

#### 3-B5. Supabase: idea_events INSERT ★ v2.2 명시
- **테이블**: `idea_events`
- **매핑**:

| 컬럼 | 값 |
|------|----|
| `idea_id` | `{{$json.idea_id}}` |
| `event_type` | `status_changed` |
| `from_status` | `expanding` |
| `to_status` | `l2_ready` |
| `actor` | `open_webui` |
| `interface` | `open_webui` |

> `idea_versions INSERT` 이후 `$json`은 idea_versions 행이며 `idea_id` 컬럼이 있으므로
> `{{$json.idea_id}}`는 정상 동작한다.
>
> ⚠️ **`from_status` 하드코딩 한계**: `from_status: expanding`은 Webhook A(3-A2b)에서
> `expanding`을 SET했다는 전제 하에 하드코딩된 값이다.
> Webhook B가 Webhook A 없이 직접 호출될 경우 실제 이전 상태와 불일치할 수 있다.
> 보다 정확한 구현이 필요하다면 3-B1 직후 `Supabase: ideas SELECT`로 현재 status를 조회한 뒤
> `from_status`에 `{{$json.status}}`를 사용한다.

---

#### 3-B6. Execute Sub-WF: WF4 임베딩 업데이트 ★ v2.2 추가
- **노드 타입**: Execute Sub-Workflow (분홍색)
- **대상**: WF4 (`version_save_workflow`)
- **전달 데이터**:

| 키 | 값 |
|----|-----|
| `idea_id` | `{{$json.idea_id}}` |

> `idea_events INSERT` 응답에는 `idea_id` 컬럼이 있으므로 `$json.idea_id` 사용 가능.

---

#### 3-B7. Telegram: L2 완료 + 승인 요청
- **노드 타입**: Telegram (노란색)
- **메시지**:
```
✅ L2 구조화 완료!

📌 아이디어: {{$node["Supabase: ideas UPDATE"].json.title}}
🤖 사용 모델: {{$node["Webhook Trigger: L2 저장"].json.model_used}}

승인하시겠습니까?
👍 승인: {{$node["Webhook Trigger: L2 저장"].json.idea_id}}
⏸️ 보류: {{$node["Webhook Trigger: L2 저장"].json.idea_id}}
```

> ⚠️ **참조 이유**: WF4 Sub-WF 실행 이후 `$json` 컨텍스트가 WF4의 반환값으로 교체된다.
> - `title`: `"Supabase: ideas UPDATE"` 노드의 응답(`ideas` 행)에서 참조
> - `model_used`, `idea_id`: Webhook B 페이로드에서 직접 참조 (`"Webhook Trigger: L2 저장"` 노드)

---

## 4. 상태 전이

```
inbox     → expanding    [Webhook A: ideas UPDATE (3-A2b) ★ v2.2.1]
expanding → l2_ready     [Webhook B 저장 완료 (3-B3)]
l2_ready  → approved     [WF1 Switch: "승인: {id}" 입력]
```

> **`organized` 상태 제거**: 이전 버전에서 `organized`가 기점 상태로 기술되었으나,
> 실제로 `organized`를 SET하는 WF가 없다. WF1은 `inbox`로 SET하므로
> Webhook A의 시작 상태는 `inbox`가 올바르다.

---

## 5. Open WebUI 연동 구현 포인트

Open WebUI의 Function 기능을 사용하여 대화 중 n8n Webhook을 호출한다.

```python
# Open WebUI Function 예시
import requests

def save_to_n8n(idea_id: str, content: dict, model_used: str):
    requests.post(
        "https://n8n.your-domain.com/webhook/idea-save-l2",
        json={
            "idea_id": idea_id,
            "action": "save_l2",
            "content": content,
            "model_used": model_used
        }
    )
```

---

## 6. 오류 처리

| 오류 상황 | 처리 방법 |
|-----------|----------|
| Open WebUI API 연결 실패 | Telegram 오류 알림 발송 |
| Supabase UPSERT 실패 | 재시도 3회 후 실패 알림 |
| 잘못된 idea_id | 400 응답 + Telegram 경고 |

---

## 7. 환경 변수

| 변수 | 설명 |
|------|------|
| `TELEGRAM_BOT_TOKEN` | Telegram Bot API 토큰 |
| `SUPABASE_URL` | Supabase 프로젝트 URL |
| `SUPABASE_KEY` | Supabase Service Role Key |
| `OPENWEBUI_API_KEY` | Open WebUI API 접근 키 |
| `DOMAIN` | Open WebUI 도메인 |
| `N8N_WEBHOOK_AUTH` | Webhook 인증 토큰 |
