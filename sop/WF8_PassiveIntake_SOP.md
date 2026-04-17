# WF8: Passive Intake 파이프라인 SOP
**워크플로우 ID**: `passive_intake_pipeline`
**버전**: v2.2 | **최종 수정**: 2026-04-12

---

## 1. 개요

| 항목 | 내용 |
|------|------|
| **목적** | 에이전트 보고서 및 Gmail에서 아이디어 후보를 자동 포착하여 저장 |
| **트리거** | A채널: Telegram ("💡" / "인사이트:" 포함) / B채널: Gmail (신뢰 발신자) |
| **주 인터페이스** | 시스템 자동 → Telegram 캡처 알림 |
| **소스 채널** | `agent_output` (Telegram) / `gmail` (Gmail) |
| **핵심 변경** | ★ v2.2: idea_events INSERT (auto_captured) 명시 |

---

## 2. 전체 채널 구조

```
채널 A: Telegram — 에이전트 보고서        채널 B: Gmail — 신뢰 발신자
[Telegram Trigger]                         [Gmail Trigger]
  "💡" / "인사이트:" 포함                   신뢰 발신자 목록 필터
    │                                           │
    ▼                                           ▼
[IF: 필터 조건 충족]                       [IF: 필터 조건 충족]
    │                                           │
    ▼                                           ▼
[AI Agent: 아이디어 후보 추출]             [AI Agent: 아이디어 후보 추출]
  반환: { idea, source, confidence }         반환: { idea, source, confidence }
  또는 null                                   또는 null
    │                                           │
    ▼                                           ▼
[IF: idea != null]                         [IF: idea != null]
    │ TRUE          │ FALSE                     │ TRUE          │ FALSE
    ▼               ▼(종료)                     ▼               ▼(종료)
[Supabase: ideas INSERT]               [Supabase: ideas INSERT]
  source_channel='agent_output'          source_channel='gmail'
    │                                           │
    ▼                                           ▼
[Supabase: idea_events INSERT]         [Supabase: idea_events INSERT]
  (auto_captured) ★ v2.2                 (auto_captured) ★ v2.2
    │                                           │
    ▼                                           ▼
[Telegram: 캡처 알림 + 딥링크]         [Telegram: 캡처 알림 + 딥링크]
```

---

## 3. 채널 A: Telegram 에이전트 보고서

### 3-A1. Telegram Trigger
- **노드 타입**: Telegram Trigger (빨간색)
- **감지 조건**: 메시지 텍스트에 `💡` 또는 `인사이트:` 포함
- **패턴**: `(💡|인사이트:)`
- **발신 주체**: OpenClaw 에이전트 또는 외부 연동 봇

---

### 3-A2. IF: 필터 조건 충족
- **노드 타입**: IF (파란색)
- **필터 조건**:
  - 메시지 길이 > 20자 (너무 짧은 메시지 제외)
  - 발신자가 화이트리스트에 포함된 Chat ID
  - 중복 메시지 아님 (최근 1시간 내 동일 텍스트 미수신)
- **FALSE**: 워크플로우 종료

---

### 3-A3. AI Agent: 아이디어 후보 추출
- **노드 타입**: AI Agent (초록색)
- **모델**: `deepseek-chat` (비용 효율)
- **역할**: 메시지에서 아이디어 요소 추출

**시스템 프롬프트**:
```
다음 메시지에서 제품/서비스/비즈니스 아이디어를 추출하세요.
아이디어가 있으면 JSON으로, 없으면 null을 반환하세요.

반환 형식:
{
  "idea": {
    "title": "아이디어 제목 (20자 이내)",
    "summary": "한 줄 요약",
    "tags": ["태그1", "태그2"],
    "confidence": 1~5
  },
  "source": "원본 메시지 출처 설명"
}

아이디어가 없으면: null
```

---

### 3-A4. IF: idea != null
- **노드 타입**: IF (파란색)
- **조건**: `{{$json.idea}} !== null`
- **TRUE**: Supabase 저장으로 진행
- **FALSE**: 워크플로우 종료 (아이디어 없음)

---

### 3-A5. Supabase: ideas INSERT
- **테이블**: `ideas`
- **매핑**:

| 컬럼 | 값 |
|------|----|
| `title` | `{{$json.idea.title}}` |
| `summary` | `{{$json.idea.summary}}` |
| `tags` | `{{$json.idea.tags}}` |
| `confidence` | `{{$json.idea.confidence}}` |
| `level` | `L1` |
| `status` | `inbox` |
| `source_channel` | `agent_output` |
| `source_message_ref` | 원본 Telegram 메시지 ID |

---

### 3-A6. Supabase: idea_events INSERT ★ v2.2
- **테이블**: `idea_events`
- **매핑**:

| 컬럼 | 값 |
|------|----|
| `idea_id` | 방금 삽입된 UUID |
| `event_type` | `auto_captured` |
| `to_status` | `inbox` |
| `actor` | `passive_intake` |
| `interface` | `telegram` |
| `detail` | `{ "source": "agent_output", "original_text": "..." }` |

---

### 3-A7. Telegram: 캡처 알림
- **노드 타입**: Telegram (노란색)
- **메시지**:
```
💡 아이디어 자동 캡처!

📌 {title}
📝 {summary}
🏷️ {tags}

확장하기: {webChatUrl}?mode=expand
무시하기: 무시: {idea_id}
```

---

## 4. 채널 B: Gmail 신뢰 발신자

### 3-B1. Gmail Trigger
- **노드 타입**: Gmail Trigger (빨간색)
- **폴링 간격**: 15분마다
- **필터**:
  - 신뢰 발신자 이메일 목록 (`TRUSTED_SENDERS`)
  - 라벨: `Inbox` 또는 `idea` 라벨

---

### 3-B2. IF: 필터 조건 충족
- **노드 타입**: IF (파란색)
- **필터 조건**:
  - `from` 필드가 신뢰 발신자 목록에 포함
  - 제목 또는 본문에 아이디어 관련 키워드 포함
  - 이미 처리된 메일 ID 아님

---

### 3-B3. AI Agent: 이메일에서 아이디어 후보 추출
- **역할**: 이메일 제목 + 본문에서 아이디어 추출
- **입력**: `{{ $json.subject }} \n {{ $json.snippet }}`

---

### 3-B4 ~ 3-B7. (채널 A와 동일한 저장 로직)
- **차이점**:
  - `source_channel` = `gmail`
  - `source_message_ref` = Gmail Message ID
  - Telegram 알림 메시지:
    ```
    📧 이메일에서 아이디어 캡처!
    발신: {sender}

    📌 {title}
    📝 {summary}

    확장하기: {webChatUrl}?mode=expand
    무시하기: 무시: {idea_id}
    ```

---

## 5. 소스 채널 분류

| 소스 | `source_channel` 값 | 트리거 |
|------|---------------------|--------|
| Telegram (직접 입력) | `telegram` | WF1 |
| 에이전트 출력 | `agent_output` | WF8-A |
| Gmail | `gmail` | WF8-B |
| Open WebUI | `open_webui` | WF2 |
| Dream Cycle | `dream_cycle` | WF9 |

---

## 6. 캡처된 아이디어 후처리

Passive Intake로 캡처된 아이디어는 `status = 'inbox'`로 저장된다.
이후 처리 흐름:
1. 사용자가 Telegram 알림 확인
2. `무시: {id}` → status = `rejected`
3. 딥링크 클릭 → Open WebUI에서 L2 확장 진행

---

## 7. 오류 처리

| 오류 상황 | 처리 방법 |
|-----------|----------|
| AI Agent null 반환 | 저장 없이 종료 (정상) |
| Gmail 연결 실패 | 재시도 3회 후 오류 로그 |
| 중복 캡처 | source_message_ref UNIQUE 제약으로 방지 |

---

## 8. 환경 변수

| 변수 | 설명 |
|------|------|
| `TELEGRAM_BOT_TOKEN` | Telegram Bot 토큰 |
| `GMAIL_OAUTH_TOKEN` | Gmail OAuth 인증 토큰 |
| `TRUSTED_SENDERS` | 신뢰 발신자 이메일 목록 (JSON 배열) |
| `SUPABASE_URL` | Supabase 프로젝트 URL |
| `SUPABASE_KEY` | Supabase Service Role Key |
| `DEEPSEEK_API_KEY` | DeepSeek API 키 |
| `DOMAIN` | Open WebUI 도메인 |
