# WF1: L1 단순 수집 SOP
**워크플로우 ID**: `intake_l1_telegram`
**버전**: v2.3.1 | **최종 수정**: 2026-04-14

> v2.3 변경 내용: Intent Classifier(무료 LLM) 추가 — dummy/bad_command/noise 3분류 처리,
> IF 노드 조건 강화 (message.text null 명시), Telegram 응답 메시지 3종 분리
>
> v2.3.1 변경 내용: Supabase 데이터 정합성 수정 —
> ① idea_events INSERT의 idea_id 참조를 `$json.idea_id`→`$json.id`로 수정 (ideas INSERT 응답 컬럼명 불일치 버그),
> ② ideas INSERT 매핑에 created_at 추가,
> ③ Sub-WF 전달 표현식 명시,
> ④ Telegram 완료 메시지 n8n 표현식 명시 (노드명 참조)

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
[IF: message.text 존재하는가?]  ★ v2.3 조건 강화 (null 명시)
    │ FALSE → [Telegram: "텍스트를 입력해 주세요 (사진·스티커는 미지원)"] → END
    │ TRUE
    ▼
[Switch Node: 정확한 명령어 패턴 분기]
    ├─ "승인: {id}"         → Supabase status UPDATE → Telegram 확인
    ├─ "보류: {id}"         → Supabase status='on_hold' → Telegram 확인
    ├─ "무시: {id}"         → Supabase status='rejected' → Telegram 확인
    ├─ "브리프: {키워드/id}" → WF6 호출
    ├─ "열린고리"            → WF7 호출
    └─ [기본] 새 입력 (명령어 아닌 모든 텍스트)
            │
            ▼
    [AI Agent: Intent Classifier]  ★ v2.3 신규
    (무료 LLM — Gemini Flash 또는 Ollama)
            │
            ▼
    [Code Node: Intent 응답 파싱 + Fallback]  ★ v2.3 신규
            │
            ▼
    [Switch Node: type 3분기]  ★ v2.3 신규
            ├─ "bad_command" → [Telegram: 명령어 형식 안내] → END
            ├─ "noise"       → [Telegram: 아이디어 예시 안내] → END
            └─ "idea"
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

### 3-2. IF: 텍스트 존재 확인 ★ v2.3 강화
- **노드 타입**: IF (파란색)
- **조건**: `{{$json.message.text != null && $json.message.text != ''}}`
- **TRUE**: Switch Node로 진행
- **FALSE**: Telegram 안내 후 종료 (사진·스티커·음성 등 텍스트 외 입력 차단)

**FALSE 응답 메시지**:
```
⚠️ 텍스트를 입력해 주세요.
(사진·스티커·음성은 현재 미지원입니다)
```

---

### 3-3. Switch Node: 명령어 분기
- **노드 타입**: Switch (파란색)
- **분기 규칙**:

| 조건 | 패턴 | 다음 단계 |
|------|------|----------|
| 승인 | `^승인: ` (콜론+공백 필수) | Supabase UPDATE → status=`approved` |
| 보류 | `^보류: ` (콜론+공백 필수) | Supabase UPDATE → status=`on_hold` |
| 무시 | `^무시: ` (콜론+공백 필수) | Supabase UPDATE → status=`rejected` |
| 브리프 | `^브리프: ` (콜론+공백 필수) | WF6 호출 |
| 열린고리 | `^열린고리$` | WF7 호출 |
| 기본 | (그 외 전체) | Intent Classifier로 진행 ★ v2.3 |

> ⚠️ 패턴에 **콜론+공백**(`": "`)을 명시해야 "승인"만 단독 입력 시 기본(Default)으로 내려가
> Intent Classifier가 `bad_command`로 분류하고 형식 안내를 돌려줄 수 있다.

---

### 3-4. AI Agent: Intent Classifier ★ v2.3 신규
- **노드 타입**: AI Agent (초록색)
- **모델**: Gemini 2.0 Flash 또는 Ollama `qwen2.5:0.5b` (아래 옵션 참고)
- **Continue on Fail**: **ON** (분류 실패 시 워크플로우 중단 방지)
- **역할**: 입력 텍스트의 의도를 3가지로 분류

**Intent Classifier 모델 옵션**:

| 옵션 | 모델 | 비용 | 일일 한도 | 특징 |
|------|------|------|----------|------|
| **Gemini 2.0 Flash** | `gemini-2.0-flash` | 무료 티어 | 1,500 req/일 | 한국어 최상급, 기존 Google API 재사용 |
| **Ollama (로컬)** | `qwen2.5:0.5b` | 완전 무료 | 무제한 | VPS 내부 실행, RAM 600MB, 외부 의존 없음 |
| **Groq** | `llama-3.1-8b` | 무료 티어 | 6,000 req/일 | 응답 최고속, 한국어 다소 약함 |

**Ollama VPS 설치 (로컬 옵션 선택 시)**:
```bash
docker run -d --name ollama -p 11434:11434 \
  -v ollama:/root/.ollama ollama/ollama

docker exec ollama ollama pull qwen2.5:0.5b
# n8n HTTP Request 노드: POST http://ollama:11434/api/generate
```

**시스템 프롬프트**:
```
당신은 텔레그램 메시지 분류기입니다.
입력 텍스트를 아래 3가지 중 하나로만 분류하세요.

- "idea"        : 아이디어, 메모, 기획, 문제 제기, 제품·서비스 아이디어
- "bad_command" : 승인/보류/무시/브리프/열린고리 관련이지만 형식 오류
- "noise"       : 인사말, 테스트, 감탄사, 의미없는 텍스트

반드시 JSON만 반환:
{"type": "idea"|"bad_command"|"noise", "reason": "한 줄 설명"}
```

---

### 3-5. Code Node: Intent 응답 파싱 + Fallback ★ v2.3 신규
- **노드 타입**: Code (파란색)
- **역할**: Intent Classifier의 JSON 응답 파싱, 실패 시 "idea"로 안전 처리

```javascript
const raw = $json.output || $json.text || $json.response || "";
try {
  const match = raw.match(/\{.*\}/s);
  const parsed = JSON.parse(match ? match[0] : "{}");
  return {
    type: parsed.type || "idea",
    reason: parsed.reason || ""
  };
} catch (e) {
  // 파싱 실패 → 메인 AI(DeepSeek)에게 위임
  return { type: "idea", reason: "parse_failed_fallback" };
}
```

> **Fallback 설계 원칙**: 분류 불가 상황에서는 "idea"로 처리해
> 최악의 경우 노이즈가 DeepSeek까지 가더라도 워크플로우가 중단되지 않게 한다.

---

### 3-6. Switch Node: type 3분기 ★ v2.3 신규
- **노드 타입**: Switch (파란색)
- **분기 조건**: `{{$json.type}}`

| type 값 | 다음 단계 |
|---------|----------|
| `bad_command` | Telegram: 명령어 형식 안내 → END |
| `noise` | Telegram: 아이디어 예시 안내 → END |
| `idea` | AI Agent: DeepSeek L1 분류로 진행 |

**bad_command 응답 메시지**:
```
⚠️ 명령어 형식을 확인해 주세요.

올바른 형식:
• 승인: {아이디어 ID}
• 보류: {아이디어 ID}
• 무시: {아이디어 ID}
• 브리프: {키워드 또는 ID}
• 열린고리  (그대로 입력)

ID는 L1 완료 메시지에서 확인할 수 있어요.
```

**noise 응답 메시지**:
```
💬 아이디어로 인식하기 어렵네요.
구체적인 아이디어나 메모를 입력해 주세요.

예시:
• "커피숍에서 로스팅 경험을 직접 파는 구독 서비스"
• "앱에서 독서 속도 측정해서 북클럽 매칭해주는 기능"

명령어 도움말: 브리프:{키워드} | 열린고리
```

---

### 3-7. AI Agent: DeepSeek L1 분류
- **노드 타입**: AI Agent (초록색)
- **모델**: `deepseek-chat`
- **역할**: 입력 텍스트에서 아이디어 핵심 요소 추출
- **추출 필드**:
  - `title`: 아이디어 제목 (20자 이내)
  - `summary`: 한 줄 요약
  - `tags`: 관련 태그 배열 (최대 5개)
  - `confidence`: 구체성 점수 (1–5)
- **출력 형식**: Structured Output Parser 사용

**시스템 프롬프트**:
```
당신은 아이디어 분류 전문가입니다.
입력된 텍스트에서 title, summary, tags, confidence를 추출하세요.
confidence는 아이디어의 구체성(1=매우 모호, 5=매우 구체적)입니다.
JSON 형식으로만 응답하세요.
```

---

### 3-8. Code Node: UUID + 딥링크 생성
- **노드 타입**: Code (파란색)
- **역할**: 아이디어 고유 ID 및 Open WebUI 딥링크 URL 생성

```javascript
const idea_id = $uuid();
const title = $json.title;
const webChatUrl = `https://chat.${$env.DOMAIN}/?idea_id=${idea_id}&mode=expand`;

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

### 3-9. Supabase: ideas INSERT
- **노드 타입**: Supabase (보라색)
- **테이블**: `ideas`
- **작업**: INSERT
- **매핑 필드**:

| Supabase 컬럼 | 값 |
|---------------|-----|
| `id` | `{{$json.idea_id}}` |
| `title` | `{{$json.title}}` |
| `summary` | `{{$json.summary}}` |
| `tags` | `{{$json.tags}}` |
| `confidence` | `{{$json.confidence}}` |
| `level` | `L1` |
| `status` | `inbox` |
| `source_channel` | `telegram` |
| `created_at` | `{{$json.created_at}}` |

> ⚠️ **노드명 주의**: 이 노드를 n8n에서 **`"Supabase: ideas INSERT"`** 라는 이름으로 저장해야
> 이후 노드에서 `$node["Supabase: ideas INSERT"].json.id`로 참조할 수 있다.

---

### 3-10. Supabase: idea_events INSERT
- **노드 타입**: Supabase (보라색)
- **테이블**: `idea_events`
- **작업**: INSERT
- **매핑 필드**:

| 컬럼 | 값 |
|------|-----|
| `idea_id` | `{{$node["Supabase: ideas INSERT"].json.id}}` |
| `event_type` | `created` |
| `to_status` | `inbox` |
| `actor` | `system` |
| `interface` | `telegram` |

> ⚠️ **참조 이유**: `ideas INSERT` 이후 `$json`은 Supabase가 반환한 행(row)으로 교체된다.
> Supabase `ideas` 테이블의 PK 컬럼명은 `id`이므로 `$json.idea_id`는 `undefined`가 된다.
> 반드시 직전 노드(`"Supabase: ideas INSERT"`)를 **명시적으로** 참조해야 한다.

---

### 3-11. Execute Sub-WF: WF5 관계 탐지
- **노드 타입**: Execute Sub-Workflow (분홍색)
- **대상**: WF5 (`idea_relation_detector`)
- **전달 데이터**:

| 키 | 값 |
|----|-----|
| `idea_id` | `{{$node["Supabase: ideas INSERT"].json.id}}` |

- **실행 방식**: 비동기 (Fire-and-forget 가능)

---

### 3-12. Execute Sub-WF: WF4 임베딩 저장
- **노드 타입**: Execute Sub-Workflow (분홍색)
- **대상**: WF4 (`version_save_workflow`)
- **전달 데이터**:

| 키 | 값 |
|----|-----|
| `idea_id` | `{{$node["Supabase: ideas INSERT"].json.id}}` |

- **실행 방식**: 비동기

---

### 3-13. Telegram: L1 완료 메시지 전송
- **노드 타입**: Telegram Send Message (노란색)
- **메시지 형식**:

```
✅ L1 정리 완료

📌 제목: {{$node["Code: UUID + 딥링크 생성"].json.title}}
📝 요약: {{$node["Code: UUID + 딥링크 생성"].json.summary}}
🏷️ 태그: {{$node["Code: UUID + 딥링크 생성"].json.tags}}
⭐ 구체성: {{$node["Code: UUID + 딥링크 생성"].json.confidence}}/5

🖥️ PC/태블릿에서 확장:
{{$node["Code: UUID + 딥링크 생성"].json.webChatUrl}}

또는: 보류: {{$node["Supabase: ideas INSERT"].json.id}}
```

> ⚠️ **참조 이유**: Telegram 메시지 노드는 WF4 Sub-WF 실행 이후에 위치하므로 `$json`이
> WF4의 반환값으로 교체된다. `title`, `summary`, `webChatUrl` 등은 반드시 Code Node를,
> `id`(아이디어 ID)는 `Supabase: ideas INSERT` 노드를 **명시적 노드명**으로 참조해야 한다.

---

## 4. 오류 처리

| 오류 상황 | 처리 방법 |
|-----------|----------|
| message.text 없음 (사진·스티커·음성) | IF 노드에서 차단 + Telegram 안내 메시지 |
| 명령어 형식 오류 (콜론·ID 누락) | Intent Classifier → `bad_command` → Telegram 형식 안내 |
| 노이즈·의미없는 입력 | Intent Classifier → `noise` → Telegram 예시 안내 |
| Intent Classifier API 실패 | Continue on Fail + Fallback → `idea`로 처리 후 계속 |
| DeepSeek AI Agent 응답 실패 | Error Trigger → Telegram 오류 알림 |
| Supabase 연결 실패 | 재시도 3회 → 실패 시 Telegram 알림 |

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
| `GEMINI_API_KEY` | Gemini API 키 (Intent Classifier: Gemini 옵션 사용 시) ★ v2.3 |
| `OLLAMA_HOST` | Ollama 서버 주소 (Intent Classifier: Ollama 옵션 사용 시, 예: `http://ollama:11434`) ★ v2.3 |
