# 아이디어 워크플로우 시스템 — 프로젝트 가이드 v2.3

> 최초 작성: 2026-04-10 | v2.0: 2026-04-12 | v2.1: 2026-04-12 | v2.2: 2026-04-12 | **v2.3: 2026-04-13**
> v2.3 변경 내용: WF1 입력 안전성 강화 — Intent Classifier(무료 LLM) 추가, dummy/bad_command/noise 3분류 처리
> 서버 실측 기준: Hostinger KVM2 (8GB RAM, 96GB NVMe) — Available 5.9GB 확인

---

## 1. 최종 개념 설명문

**Telegram에 아이디어를 기록하면, 시스템이 이를 하나의 아이디어 항목으로 생성한다. L1 수집은 Telegram으로 빠르게 처리되며, L2 구조화 확장과 L3 고도화는 Open WebUI 기반 웹 채팅 인터페이스에서 AI와 깊이 있게 진행한다. 사용자가 승인하면 해당 아이디어를 구조화된 형태로 Supabase에 저장하고, 버전 이력과 아이디어 간 관계를 자동으로 관리한다. Dream Cycle이 매주 방치된 아이디어를 찾아 알리고, Passive Intake가 에이전트 대화나 메일에서 아이디어 후보를 자동 수집한다. 사용자가 최종안으로 확정할 때까지 아이디어를 지속 추적하고 발전시킨다.**

---

## 2. 인터페이스 이원화 전략 ★ v2.1 핵심

### 채널별 역할 분리 원칙

```
Telegram = 알림창 + 승인창
Open WebUI = 작업실
```

이 분리는 각 도구를 본래 강점에만 집중시킨다.
Telegram은 빠른 포착과 최종 승인에 최적화되어 있고,
Open WebUI는 긴 AI 대화, 모델 전환, 이전 컨텍스트 참조에 최적화되어 있다.

### Telegram이 담당하는 것

| 기능 | 명령어/형태 |
|------|------------|
| L1 아이디어 최초 수집 (이동 중) | 텍스트 또는 음성 입력 |
| Dream Cycle 주간 알림 수신 | 시스템 자동 발송 |
| Passive Intake 캡처 알림 | 시스템 자동 발송 |
| 아이디어 관계 탐지 알림 | 시스템 자동 발송 |
| Open WebUI 딥링크 수신 | 버튼 or URL |
| L2/L3 완료 후 최종 승인 | `승인: {id}` |
| 상태 변경 명령 | `보류: {id}`, `무시: {id}` |
| Open Loop 현황 조회 | `열린고리` |
| 빠른 브리프 조회 | `브리프: {키워드}` |

### Open WebUI가 담당하는 것

| 기능 | 설명 |
|------|------|
| L2 구조화 확장 전체 대화 | 문제/가치/대상/리스크 AI 대화 |
| L3 교차 검토 결과 읽기 + 토론 | DeepSeek·GPT·Gemini 결과 비교 |
| 모델 전환 실험 | 같은 아이디어를 다른 AI로 재검토 |
| 긴 브리프 문서 읽기 | 전체 이력 포함 브리프 |
| 아이디어 관계 탐색 | 연관 아이디어 대화형 탐색 |
| 버전 비교 및 방향 결정 | 이전 버전과 현재 버전 비교 |

### 전체 흐름 요약

```
[이동 중 — Telegram]
아이디어 입력
    ↓
L1 자동 분류 완료
    ↓
Telegram 응답:
"✅ L1 완료. PC/태블릿에서 확장하세요.
 🔗 https://chat.your-domain.com/?idea_id=xxx&mode=expand"
    ↓
[PC/태블릿 — Open WebUI]
링크 클릭 → 해당 아이디어 컨텍스트 자동 로드
    ↓
AI와 L2 대화 (원하면 모델 전환하며 실험)
    ↓
완료 후 n8n Webhook 호출 → Supabase 저장
    ↓
Telegram 알림: "L2 완료. 승인하시겠습니까?"
    ↓
[Telegram]
"승인: {id}" 입력 → 확정 저장
```

---

## 3. Open WebUI 설치 및 설정 ★ v2.1 신규

### 서버 사전 준비 (실측치 기준)

```bash
# 현재 KVM2 상태 (2026-04-12 실측)
# RAM Available: 5.9GB ✅
# Disk 여유: 79GB ✅
# Swap: 0B ⚠️ → 먼저 추가 필요

# Step 1: Swap 4GB 추가 (필수)
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# 확인
free -h
# Swap: 4.0Gi 0B 4.0Gi 로 표시되면 완료
```

### Open WebUI Docker 설치

```bash
# Step 2: Open WebUI 컨테이너 실행
docker run -d   --name open-webui   --restart always   -p 3000:8080   -v open-webui:/app/backend/data   -e WEBUI_SECRET_KEY=your-random-secret-key   -e ENABLE_SIGNUP=false   -e DEFAULT_MODELS=deepseek-chat   ghcr.io/open-webui/open-webui:main
```

### Traefik 라벨 추가 (docker-compose.yml 수정)

기존 Traefik을 이미 사용 중이므로, Open WebUI docker-compose에 라벨만 추가한다.

```yaml
# open-webui/docker-compose.yml
version: '3.8'
services:
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    restart: always
    ports:
      - "3000:8080"
    volumes:
      - open-webui:/app/backend/data
    environment:
      - WEBUI_SECRET_KEY=${WEBUI_SECRET_KEY}
      - ENABLE_SIGNUP=false
      - DEFAULT_MODELS=deepseek-chat
      - OPENAI_API_BASE_URL=https://api.deepseek.com/v1
      - OPENAI_API_KEY=${DEEPSEEK_API_KEY}
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.openwebui.rule=Host(`chat.your-domain.com`)"
      - "traefik.http.routers.openwebui.entrypoints=websecure"
      - "traefik.http.routers.openwebui.tls.certresolver=letsencrypt"
      - "traefik.http.services.openwebui.loadbalancer.server.port=8080"

volumes:
  open-webui:
```

### Open WebUI에 AI API 연결 설정

Open WebUI 관리자 패널(Settings → Connections)에서 아래와 같이 등록한다.

| API | Base URL | 비고 |
|-----|----------|------|
| **DeepSeek** | `https://api.deepseek.com/v1` | 기본 모델 |
| **OpenAI** | `https://api.openai.com/v1` | GPT-4o, GPT-4o-mini |
| **Google** | `https://generativelanguage.googleapis.com/v1beta` | Gemini Pro |
| **OpenRouter** | `https://openrouter.ai/api/v1` | 모델 폴백용 |

### n8n과의 연결: Open WebUI → n8n Webhook

Open WebUI에서 대화 중 아이디어를 저장하거나 워크플로우를 실행할 때, n8n Webhook을 호출하는 방식으로 연결한다.

```
[Open WebUI 사용자가 "저장" 명령 입력]
    → Open WebUI의 Function 기능으로 HTTP 요청 전송
    → n8n Webhook: POST https://n8n.your-domain.com/webhook/idea-save
    → n8n이 Supabase에 저장 + Telegram 알림 발송
```

#### n8n Webhook에서 받을 JSON 구조

```json
{
  "idea_id": "uuid-here",
  "action": "save_l2",
  "content": {
    "problem": "...",
    "target_user": "...",
    "core_value": "...",
    "solution": "...",
    "risks": "..."
  },
  "session_id": "openwebui-session-id",
  "model_used": "deepseek-chat"
}
```

### 딥링크 세션 연결 구현

Telegram에서 Open WebUI로 컨텍스트를 전달하는 핵심 메커니즘이다.

```javascript
// n8n Code 노드: L1 완료 후 Telegram 메시지 생성
const idea_id = $json.idea_id;
const title = $json.title;
const webChatUrl = `https://chat.your-domain.com/?idea_id=${idea_id}&mode=expand`;

return {
  telegram_message: `✅ L1 정리 완료

📌 제목: ${title}
🆔 ID: ${idea_id}

다음 단계:
🖥️ PC/태블릿에서 확장: ${webChatUrl}

또는 Telegram에서:
보류: ${idea_id}`
};
```

#### Open WebUI에서 URL 파라미터 처리 (System Prompt 자동 주입)

Open WebUI의 Model 설정에서 System Prompt를 아래와 같이 구성한다.
n8n이 idea_id를 받아 Supabase에서 데이터를 조회해 시스템 프롬프트에 주입하는 방식으로 동작한다.

```
n8n Webhook (/webhook/load-idea):
  1. idea_id로 Supabase에서 아이디어 전체 조회
  2. 브리프 JSON 생성
  3. Open WebUI API로 System Prompt 주입

System Prompt 템플릿:
"당신은 아이디어 고도화 전문가입니다.
 현재 작업 중인 아이디어:
 - 제목: {title}
 - 현재 레벨: {level}
 - 요약: {summary}
 - 현재 상태: {status}
 - 지금까지의 내용: {contents}
 L2 수준으로 이 아이디어를 함께 구체화해 주세요."
```

---

## 4. 아이디어 성숙도 레벨

| 레벨 | 이름 | 주 인터페이스 | 설명 |
|------|------|--------------|------|
| L1 | 단순 수집 | **Telegram** | 이동 중 빠른 포착, AI 자동 분류 |
| L2 | 구조화 확장 | **Open WebUI** | 문제/가치/대상/리스크 AI 대화 |
| L3 | 고도화 검토 | **Open WebUI** | 복수 AI 교차 검토 + 의사결정 |

### 아이디어 상태값 (10가지)

```
inbox → organized → expanding → l2_ready
→ refining → l3_ready → approved → finalized
→ on_hold (언제든 복귀 가능)
→ rejected (최종 폐기)
```

### 상태 전이 규칙

- `inbox` → `organized` : AI가 L1 분류 완료 (Telegram 자동)
- `organized` → `expanding` : Open WebUI에서 확장 시작
- `expanding` → `l2_ready` : Open WebUI에서 AI 대화 완료 → n8n Webhook 호출
- `l2_ready` → `approved` : Telegram에서 "승인: {id}" 입력
- `approved` → `refining` : Open WebUI에서 "고도화" 명령
- `refining` → `l3_ready` : 복수 AI 교차 검토 완료 (Open WebUI)
- `l3_ready` → `finalized` : Telegram에서 최종 승인
- 모든 상태 → `on_hold` : Telegram에서 "보류: {id}"

---

## 5. 전체 시스템 아키텍처 (v2.2) ★ 수정

> v2.2 변경: INPUT LAYER에 Open WebUI 명시 추가, Slack 입력은 현재 미구현으로 제거,
> OUTPUT LAYER에 GitHub 추가, Open WebUI도 출력 채널로 명시

```
┌─────────────────────────────────────────────────────────────┐
│                      INPUT LAYER                            │
│  Telegram(빠른포착·승인) │ Open WebUI(심화작업) │ Gmail     │
│  OpenClaw(에이전트 출력)                                    │
└──────────┬──────────────────┬───────────────────────────────┘
           │                  │
           ▼                  ▼
┌─────────────────────────────────────────────────────────────┐
│              n8n WORKFLOW LAYER (Hostinger)                  │
│                                                             │
│  WF1: L1 수집          WF2: L2 확장 (Open WebUI 연동)      │
│  WF3: L3 고도화        WF4: 버전 저장 + 임베딩 (Sub-WF)    │
│  WF5: 관계 탐지 (Sub-WF)  WF6: 브리프 생성                 │
│  WF7: Open Loop        WF8: Passive Intake                  │
│  WF9: Dream Cycle                                           │
└──────────────────────────────┬──────────────────────────────┘
                               │
               ┌───────────────┼──────────────┐
               ▼               ▼              ▼
┌───────────────────┐  ┌──────────────┐  ┌──────────────┐
│     Supabase      │  │   GitHub     │  │   OpenClaw   │
│   PostgreSQL      │  │  (md 백업)   │  │  (에이전트)  │
│   + pgvector      │  └──────────────┘  └──────────────┘
└───────────────────┘
               │
               ▼
┌─────────────────────────────────────────────────────────────┐
│                     OUTPUT LAYER                            │
│  Telegram(알림·승인) │ Open WebUI(결과 주입) │ Notion      │
│  Google Workspace    │ GitHub(md 백업)                      │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. Supabase PostgreSQL 스키마 (v2.2 — 7개 테이블)

> v2.2 변경: 테이블명 `idea_relations` 통일 확인 (이전 다이어그램의 `ideas_relations` 오타 수정)

### 사전 준비

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

### 테이블 1: ideas

```sql
CREATE TABLE ideas (
  id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title               TEXT NOT NULL,
  summary             TEXT,
  level               TEXT NOT NULL DEFAULT 'L1'
                        CHECK (level IN ('L1', 'L2', 'L3')),
  status              TEXT NOT NULL DEFAULT 'inbox',
  tags                TEXT[],
  source_channel      TEXT NOT NULL DEFAULT 'telegram',
  -- 'telegram' | 'gmail' | 'agent_output'
  -- 'open_webui' | 'dream_cycle'
  source_message_ref  TEXT,
  owner               TEXT DEFAULT 'founder',
  confidence          INTEGER CHECK (confidence BETWEEN 1 AND 5),
  current_version     INTEGER DEFAULT 1,
  current_git_ref     TEXT,
  embedding           vector(1024),
  webui_session_id    TEXT,  -- ← v2.1 추가: Open WebUI 세션 추적
  created_at          TIMESTAMPTZ DEFAULT NOW(),
  updated_at          TIMESTAMPTZ DEFAULT NOW(),
  approved_at         TIMESTAMPTZ,
  finalized_at        TIMESTAMPTZ
);

CREATE INDEX ON ideas USING ivfflat (embedding vector_cosine_ops)
  WITH (lists = 100);
```

### 테이블 2: idea_contents

```sql
CREATE TABLE idea_contents (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  idea_id         UUID REFERENCES ideas(id) ON DELETE CASCADE,
  problem         TEXT,
  target_user     TEXT,
  core_value      TEXT,
  solution        TEXT,
  differentiator  TEXT,
  risks           TEXT,
  open_questions  TEXT,
  next_actions    TEXT,
  raw_content     TEXT,
  elaborated_via  TEXT DEFAULT 'telegram',
  -- 'telegram' | 'open_webui'
  model_used      TEXT,
  -- 어떤 AI 모델로 확장했는지 기록
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);
```

### 테이블 3: idea_versions (append-only)

```sql
CREATE TABLE idea_versions (
  id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  idea_id          UUID REFERENCES ideas(id) ON DELETE CASCADE,
  version_no       INTEGER NOT NULL,
  content_snapshot JSONB NOT NULL,
  change_reason    TEXT,
  changed_by       TEXT,
  git_commit_sha   TEXT,
  git_tag          TEXT,
  approved_by      TEXT,
  interface_used   TEXT DEFAULT 'telegram',
  -- 'telegram' | 'open_webui'
  created_at       TIMESTAMPTZ DEFAULT NOW()
);
```

### 테이블 4: idea_events

```sql
CREATE TABLE idea_events (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  idea_id     UUID REFERENCES ideas(id) ON DELETE CASCADE,
  event_type  TEXT NOT NULL,
  from_status TEXT,
  to_status   TEXT,
  detail      JSONB,
  actor       TEXT,
  interface   TEXT DEFAULT 'telegram',
  -- 'telegram' | 'open_webui' | 'system'
  created_at  TIMESTAMPTZ DEFAULT NOW()
);
```

### 테이블 5: idea_ai_rounds

```sql
CREATE TABLE idea_ai_rounds (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  idea_id       UUID REFERENCES ideas(id) ON DELETE CASCADE,
  round_no      INTEGER NOT NULL,
  ai_source     TEXT NOT NULL,
  prompt        TEXT,
  response      TEXT,
  critique      TEXT,
  synthesis     TEXT,
  interface     TEXT DEFAULT 'open_webui',
  -- L2/L3는 주로 open_webui에서 발생
  created_at    TIMESTAMPTZ DEFAULT NOW()
);
```

### 테이블 6: idea_decision_log

```sql
CREATE TABLE idea_decision_log (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  idea_id       UUID REFERENCES ideas(id) ON DELETE CASCADE,
  decision      TEXT NOT NULL,
  rationale     TEXT,
  alternatives  TEXT,
  outcome       TEXT CHECK (outcome IN ('adopted', 'deferred', 'rejected')),
  decided_by    TEXT,
  decided_via   TEXT DEFAULT 'telegram',
  -- 승인은 Telegram에서
  created_at    TIMESTAMPTZ DEFAULT NOW()
);
```

### 테이블 7: idea_relations

```sql
CREATE TABLE idea_relations (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  from_idea_id  UUID REFERENCES ideas(id) ON DELETE CASCADE,
  to_idea_id    UUID REFERENCES ideas(id) ON DELETE CASCADE,
  relation_type TEXT NOT NULL,
  -- 'child_of' | 'extends' | 'conflicts_with' | 'duplicate' | 'depends_on'
  note          TEXT,
  created_by    TEXT DEFAULT 'system',
  created_at    TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(from_idea_id, to_idea_id, relation_type)
);
```

### 시맨틱 검색 함수

```sql
CREATE OR REPLACE FUNCTION search_ideas_semantic(
  query_embedding vector(1024),
  match_count INT DEFAULT 5,
  filter_status TEXT DEFAULT NULL
)
RETURNS TABLE(
  id UUID, title TEXT, summary TEXT,
  tags TEXT[], level TEXT, status TEXT,
  similarity FLOAT
)
AS $$
  SELECT id, title, summary, tags, level, status,
    1 - (embedding <=> query_embedding) AS similarity
  FROM ideas
  WHERE embedding IS NOT NULL
    AND (filter_status IS NULL OR status = filter_status)
  ORDER BY embedding <=> query_embedding
  LIMIT match_count;
$$ LANGUAGE sql;
```

---

## 7. n8n 워크플로우 설계 (v2.2 — 9개) ★ 수정

> v2.2 변경 사항 요약:
> - WF1: IF 노드(텍스트 존재 확인) 명시
> - WF2: save 플로우에 WF4(임베딩 업데이트) 호출 명시, idea_events INSERT 강조
> - WF3: Merge+Aggregate 노드 추가 명시, idea_ai_rounds INSERT 위치 명확화
> - WF4/WF5: Sub-workflow 독립 분리 원칙 강조
> - WF6: idea_events INSERT + Open WebUI 딥링크 명시
> - WF8: idea_events INSERT 명시

---

### WF 1: L1 단순 수집 (intake_l1_telegram)

**트리거**: Telegram 메시지 수신
**인터페이스**: Telegram 전용
**호출하는 Sub-WF**: WF4 (임베딩), WF5 (관계 탐지)

```
[Telegram Trigger]
    → [IF: message.text 존재하는가?]  ← ★ v2.2 명시
      False → [Telegram: "텍스트를 입력해 주세요 (사진·스티커는 미지원)"] → END
        ↓ True
    → [Switch: 정확한 명령어 패턴 분기]
        ├─ "승인: "    → Supabase status 업데이트 → Telegram 확인
        ├─ "보류: "    → Supabase status='on_hold' → Telegram 확인
        ├─ "무시: "    → Supabase status='rejected' → Telegram 확인
        ├─ "브리프: "  → WF 6 호출
        ├─ "열린고리"  → WF 7 호출
        └─ [기본] 새 입력 (명령어 아닌 모든 텍스트)
              ↓
        [AI Agent: Intent Classifier (무료 LLM)]  ← ★ v2.3 신규
            모델: Gemini 2.0 Flash 또는 Ollama (qwen2.5:0.5b)
            Continue on Fail: ON
            System Prompt:
              당신은 텔레그램 메시지 분류기입니다.
              입력 텍스트를 아래 3가지 중 하나로만 분류하세요.
              - "idea"        : 아이디어, 메모, 기획, 문제 제기, 제품·서비스 아이디어
              - "bad_command" : 승인/보류/무시/브리프/열린고리 관련이지만 형식 오류
              - "noise"       : 인사말, 테스트, 감탄사, 의미없는 텍스트
              반드시 JSON만 반환:
              {"type": "idea"|"bad_command"|"noise", "reason": "한 줄 설명"}
              ↓
        [Code: Intent 응답 파싱 + Fallback]  ← ★ v2.3 신규
            const raw = $json.output || $json.text || "";
            try {
              const parsed = JSON.parse(raw.match(/\{.*\}/s)?.[0] || "{}");
              return { type: parsed.type || "idea", reason: parsed.reason || "" };
            } catch(e) {
              return { type: "idea", reason: "parse_failed_fallback" };
            }
            // 분류 실패 시 "idea"로 fallback → 메인 AI에게 위임
              ↓
        [Switch: type 값으로 분기]  ← ★ v2.3 신규
            ├─ "bad_command"
            │     → [Telegram: 명령어 형식 안내 메시지] → END
            ├─ "noise"
            │     → [Telegram: 아이디어 예시 안내 메시지] → END
            └─ "idea"
                  → [AI Agent: L1 분류 (deepseek-chat)]
                        추출: title / summary / tags / confidence
                        Output: Structured Output Parser
                  → [Code: UUID + 딥링크 URL 생성]
                        webChatUrl = `https://chat.{domain}/?idea_id={id}&mode=expand`
                  → [Supabase: ideas INSERT]
                  → [Supabase: idea_events INSERT (created)]
                  → [Execute Sub-WF: WF 5 관계 탐지 호출]  ← 독립 Sub-WF
                  → [Execute Sub-WF: WF 4 Cohere 임베딩 저장 호출]  ← 독립 Sub-WF
                  → [Telegram: 완료 메시지 + 딥링크 전송]

[Error Trigger] → [Telegram: 오류 알림]
```

**Intent Classifier 선택 옵션 (v2.3):**

| 옵션 | 모델 | 비용 | 일일 한도 | 특징 |
|------|------|------|----------|------|
| **Gemini 2.0 Flash** | `gemini-2.0-flash` | 무료 티어 | 1,500 req/일 | 한국어 최상급, 가이드 기존 API 활용 |
| **Ollama (로컬)** | `qwen2.5:0.5b` | 완전 무료 | 무제한 | VPS 내부 실행, RAM 600MB, API 다운 없음 |
| **Groq (llama3)** | `llama-3.1-8b` | 무료 티어 | 6,000 req/일 | 응답 최고속, 한국어 다소 약함 |

**Ollama VPS 설치 (로컬 옵션 선택 시):**

```bash
docker run -d --name ollama -p 11434:11434 \
  -v ollama:/root/.ollama ollama/ollama

docker exec ollama ollama pull qwen2.5:0.5b
# n8n HTTP Request 노드: POST http://ollama:11434/api/generate
```

**Telegram 응답 메시지 형식:**

```
# ① 정상 완료 (type: "idea")
✅ L1 정리 완료

📌 제목: {title}
📝 요약: {summary}
🏷️ 태그: {tags}
⭐ 구체성: {confidence}/5

🖥️ PC/태블릿에서 확장:
{webChatUrl}

또는: 보류: {idea_id}
```

```
# ② 형식 오류 명령어 (type: "bad_command")
⚠️ 명령어 형식을 확인해 주세요.

올바른 형식:
• 승인: {아이디어 ID}
• 보류: {아이디어 ID}
• 무시: {아이디어 ID}
• 브리프: {키워드 또는 ID}
• 열린고리  (그대로 입력)

ID는 L1 완료 메시지에서 확인할 수 있어요.
```

```
# ③ 의미없는 입력 (type: "noise")
💬 아이디어로 인식하기 어렵네요.
구체적인 아이디어나 메모를 입력해 주세요.

예시:
• "커피숍에서 로스팅 경험을 직접 파는 구독 서비스"
• "앱에서 독서 속도 측정해서 북클럽 매칭해주는 기능"

명령어 도움말: 브리프:{키워드} | 열린고리
```

---

### WF 2: L2 웹 채팅 연동 (expand_l2_openwebui)

**트리거**: Open WebUI에서 n8n Webhook 호출
**인터페이스**: Open WebUI (주) + Telegram (승인)

```
[Webhook A — 아이디어 로드]
[n8n Webhook Trigger: POST /webhook/idea-load]
  payload: { idea_id, session_id }
    → [Supabase: 해당 아이디어 전체 조회]
        (ideas + idea_contents + idea_versions 최근 3개)
    → [Code: System Prompt용 컨텍스트 JSON 생성]
    → [HTTP Request: Open WebUI API — System Prompt 주입]
        POST https://chat.{domain}/api/chat/completions
        {
          "session_id": "{session_id}",
          "system": "현재 아이디어 컨텍스트: {context_json}"
        }
    → [Telegram: "🖥️ Open WebUI 세션 준비 완료. 확장을 시작하세요."]

[Webhook B — L2 저장]
[n8n Webhook Trigger: POST /webhook/idea-save-l2]
  payload: { idea_id, content, model_used, session_id }
    → [Supabase: idea_contents UPSERT]
        elaborated_via = 'open_webui'
        model_used = payload.model_used
    → [Supabase: ideas UPDATE (status='l2_ready')]
    → [Supabase: idea_versions INSERT]
    → [Supabase: idea_events INSERT (status_changed, interface='open_webui')]  ← ★ v2.2 명시
    → [Execute Sub-WF: WF 4 임베딩 업데이트 호출]  ← ★ v2.2 추가 (누락 수정)
    → [Telegram: "✅ L2 완료. 승인하시겠습니까?
                  승인: {idea_id} | 보류: {idea_id}"]
```

---

### WF 3: L3 고도화 (refine_l3_openwebui)

**트리거**: Open WebUI Webhook 또는 Telegram "고도화: {id}"
**인터페이스**: Open WebUI (주) + Telegram (승인)

```
[Webhook or Telegram Trigger]
    → [Supabase: 전체 아이디어 데이터 조회 (L2 기준)]
    → [Code: 4개 AI용 프롬프트 생성]  ← ★ v2.2 명시
    → [병렬 실행 4개 (Sub-WF 또는 Branch)]
        ├─ [AI Agent: DeepSeek] 강점·약점·리스크 분석
        │     → [Supabase: idea_ai_rounds INSERT (ai_source='deepseek')]
        ├─ [AI Agent: GPT-4o] 시장 적합성·실행 가능성
        │     → [Supabase: idea_ai_rounds INSERT (ai_source='gpt-4o')]
        ├─ [AI Agent: Gemini] 대안 접근법·개선 방향
        │     → [Supabase: idea_ai_rounds INSERT (ai_source='gemini')]
        └─ [Cohere RAG] 유사 아이디어 검색
              → [Supabase: idea_ai_rounds INSERT (ai_source='cohere')]
    → [Merge + Aggregate: 4개 결과 통합]  ← ★ v2.2 추가 (누락 수정)
    → [AI Agent: GPT-4o — 종합 의견 생성]
    → [Supabase: idea_events INSERT (l3_review_completed)]
    → [HTTP Request: Open WebUI에 결과 스트리밍 주입]
    → [Telegram: "🔬 L3 교차 검토 완료. Open WebUI에서 결과를 확인하세요.
                  최종 승인: 승인: {id} | 보류: 보류: {id}"]
```

---

### WF 4: 버전 저장 + 임베딩 업데이트 (version_save_workflow) — 독립 Sub-WF

**트리거**: 다른 워크플로우에서 Sub-workflow로 호출 (WF1, WF2, WF3)
**인터페이스**: 시스템 내부

> ★ v2.2 강조: 반드시 독립 Sub-workflow로 분리한다.
> WF1, WF2, WF3 모두에서 호출하므로 재사용성 보장 필요.

```
[Execute Sub-Workflow 노드로 호출됨]
    → [Supabase: 현재 ideas + idea_contents 조회]
    → [Code: 스냅샷 JSON 생성]
    → [Supabase: idea_versions INSERT]
    → [HTTP Request: Cohere API — 임베딩 생성]
        model: embed-multilingual-v3.0
        input: title + summary
    → [Supabase: ideas UPDATE (embedding = 벡터값)]
```

---

### WF 5: 관계 자동 탐지 (idea_relation_detector) — 독립 Sub-WF

**트리거**: WF 1에서 Sub-workflow 호출
**인터페이스**: 시스템 내부 → Telegram 알림

> ★ v2.2 강조: 반드시 독립 Sub-workflow로 분리한다.

```
[Execute Sub-Workflow 호출]
    → [Supabase: 기존 ideas 목록 조회 (최근 90일)]
    → [IF: 기존 아이디어 5개 이상]  ← ★ v2.2 IF 노드 1
        → [AI Agent: 관계 탐지 (deepseek-chat)]
            반환: { relations: [{ to_idea_id, type, reason }] }
        → [IF: relations 비어있지 않음]  ← ★ v2.2 IF 노드 2
            → [Supabase: idea_relations INSERT]
            → [Supabase: idea_events INSERT (relation_found)]
            → [Telegram: "🔗 관련 아이디어: {제목A} ↔ {제목B} ({type})"]
```

---

### WF 6: 작업 브리프 (idea_brief_on_demand)

**트리거**: Telegram "브리프: {키워드/id}"
**인터페이스**: Telegram (빠른 조회) + Open WebUI (상세 조회)

```
[Telegram Trigger: "브리프:" 감지]
    → [Code: UUID인지 키워드인지 판단]
    → [Switch]
        ├─ UUID → Supabase: idea + contents + versions(3) + ai_rounds(5)
        └─ 키워드 → search_ideas_semantic 호출 (상위 3개)
    → [AI Agent: 브리프 생성 (gpt-4o-mini)]
        형식: ## 핵심 요약 / ## 현재 상태 /
              ## 미해결 질문 / ## AI 검토 요점 / ## 다음 권장 액션
    → [Telegram: 브리프 전송]
    → [Telegram: "더 상세히 보기: {webChatUrl}?mode=brief"]  ← ★ v2.2 명시
    → [Supabase: idea_events INSERT (brief_generated)]  ← ★ v2.2 명시
```

---

### WF 7: Open Loop Tracking (open_loop_tracker)

**트리거**: Telegram "열린고리"
**인터페이스**: Telegram

```
[Telegram Trigger: "열린고리"]
    → [Supabase: 미완료 아이디어 조회]
        WHERE status NOT IN ('finalized', 'on_hold', 'rejected')
        ORDER BY level DESC, updated_at ASC
    → [Code: 긴급도 점수 계산]
        urgency = stale_days * 0.5 + confidence * 5
                + (L3: +20, L2: +10, L1: +0)
    → [Code: Telegram 메시지 포맷팅]  ← ★ v2.2 추가 (2번째 Code 노드 역할 명시)
    → [Telegram: 결과 전송]
        "🔓 열린 고리 ({N}개)
         🔴 L3: {제목} — {N}일째 대기
         🟡 L2: {제목} — {N}일째 대기
         ⚪ L1: {제목} — {N}일째 대기
         ⚡ 가장 긴급: {top 3}"
```

---

### WF 8: Passive Intake 파이프라인

**트리거**: 에이전트 출력 / Gmail
**인터페이스**: 시스템 자동 → Telegram 알림

```
[A. Telegram — 에이전트 보고서에서 추출]
[Telegram Trigger: "💡" 또는 "인사이트:" 포함 메시지]
    → [IF: 필터 조건 충족]
    → [AI Agent: 아이디어 후보 추출]
        반환: { idea, source, confidence } 또는 null
    → [IF: idea != null]
        → [Supabase: ideas INSERT (source_channel='agent_output')]
        → [Supabase: idea_events INSERT (auto_captured)]  ← ★ v2.2 명시
        → [Telegram: "💡 캡처됨. 확장: {webChatUrl} | 무시: 무시: {id}"]

[B. Gmail — 신뢰 발신자에서 추출]
[Gmail Trigger] → [IF: 필터 조건 충족]
    → [AI Agent: 아이디어 후보 추출]
    → [IF: idea != null]
        → [Supabase: ideas INSERT (source_channel='gmail')]
        → [Supabase: idea_events INSERT (auto_captured)]  ← ★ v2.2 명시
        → [Telegram: "📧 메일에서 캡처됨: {webChatUrl}"]
```

---

### WF 9: Dream Cycle 자동 유지보수

**트리거**: Schedule — 매주 월요일 08:00
**인터페이스**: 시스템 자동 → Telegram + Notion

```
[Schedule Trigger: 매주 월요일 08:00]
    → [Split In Batches: 6가지 점검 병렬 실행]

점검 1 (BQ1) — inbox 7일 이상 방치 → IF → Telegram 알림
점검 2 (BQ2) — L1 organized 14일 이상 미확장 → IF → Telegram 알림
점검 3 (BQ3) — AI 라운드 3회 이상, 미승인 → IF → Telegram 알림
점검 4 (BQ4) — 중복 의심 탐지 → IF → AI Agent → Telegram 알림
점검 5 (BQ5) — AI 라운드 10회 초과 (압축 필요) → IF → Telegram 알림
점검 6 (BQ6) — 주간 브리핑 생성 → AI Agent → Telegram + Notion
```

---

## 8. AI API 역할 분담 (v2.2)

| AI | 역할 | 주 인터페이스 | 사용 워크플로우 |
|----|------|--------------|----------------|
| **DeepSeek** | L1 분류, 관계 탐지, 비용 효율 작업 | 시스템 내부 | WF 1, 5 |
| **GPT-4o-mini** | 브리프 생성, 주간 브리핑 | Telegram | WF 6, 9 |
| **GPT-4o** | L3 종합 의견, 고품질 분석 | Open WebUI | WF 3 |
| **Gemini Pro** | L3 대안 제안, 창의적 검토 | Open WebUI | WF 3 |
| **Cohere** | RAG 유사 검색, 임베딩 생성 | 시스템 내부 | WF 3, 4 |
| **Perplexity** | 최신 트렌드/시장 조사 | 수동 (웹) | 필요 시 |

### Open WebUI에서 직접 사용하는 모델

```
L2 확장 권장: deepseek-chat (빠름, 저렴)
             또는 gpt-4o-mini (균형)
L3 심화 권장: gpt-4o (분석 깊이)
             또는 gemini-pro (창의적 관점)
실험·비교용: 여러 모델 동시 실행 (Open WebUI 멀티모델 기능 활용)
```

---

## 9. Telegram 명령어 체계 (v2.2 최종)

| 명령어 | 실행 | 인터페이스 |
|--------|------|-----------|
| `{아이디어 텍스트}` | WF 1 L1 수집 | Telegram |
| `승인: {id}` | 상태 → approved/finalized | Telegram |
| `보류: {id}` | 상태 → on_hold | Telegram |
| `무시: {id}` | Passive Intake 항목 무시 | Telegram |
| `브리프: {키워드/id}` | WF 6 즉시 브리프 | Telegram |
| `열린고리` | WF 7 미완료 현황 | Telegram |
| L2 확장 | Open WebUI 딥링크 클릭 | Open WebUI |
| L3 고도화 | Open WebUI에서 명령 | Open WebUI |
| 모델 전환 | Open WebUI 내 전환 | Open WebUI |
| 버전 비교 | Open WebUI 대화 | Open WebUI |

---

## 10. 환경 구성 (v2.2)

### 인프라

| 구성요소 | 도구 | 역할 | 상태 |
|----------|------|------|------|
| **VPS** | Hostinger KVM2 | 서버 (8GB RAM, 96GB NVMe) | ✅ 운영 중 |
| **Automation** | n8n (Hostinger) | 워크플로우 오케스트레이션 | ✅ 운영 중 |
| **Web Chat UI** | **Open WebUI** (Hostinger) | L2/L3 심화 작업 인터페이스 | 🔧 설치 예정 |
| **Tunnel** | Cloudflare (운영) / ngrok (테스트) | 외부 Webhook 수신 | ✅ 운영 중 |
| **AI Agent** | OpenClaw (Hostinger) | 에이전트 런타임 | ✅ 운영 중 |
| **Database** | Supabase PostgreSQL | 아이디어 데이터 + 벡터 검색 | ✅ 설정 예정 |
| **Backup DB** | MySQL (Gabia) | 보조 백업 | - |

### 서버 리소스 현황 (실측 기준 — 2026-04-12)

```
[서버 구성 — Hostinger KVM2]
  Docker 컨테이너:
  ├─ OpenClaw  (1,045MB)  ✅ 운영 중
  ├─ n8n 메인  (333MB)    ✅ 운영 중
  ├─ n8n 0xoc  (298MB)    ✅ 운영 중
  ├─ Traefik   (18MB)     ✅ 운영 중
  └─ Open WebUI (~500MB)  ← v2.1 추가 예정

  총 예상 RAM 사용: ~2.4GB / 8GB (여유: 5.4GB ✅)

⚠️ Swap 추가 필요: sudo fallocate -l 4G /swapfile
```

### AI API

| API | 용도 | 비용 유형 |
|-----|------|----------|
| DeepSeek | L1/L2 처리, 관계 탐지 | 유료 (저렴) |
| OpenAI (GPT-4o/mini) | L3 분석, 브리프 | 유료 |
| Google AI Studio | Gemini Pro | 무료 티어 |
| Cohere | 임베딩 + RAG | 무료 기업용 |

---

## 11. 단계별 구축 로드맵 (v2.2 — 8 Phase)

### Phase 0 (즉시, 30분): 서버 안전망 구축

- [ ] Swap 4GB 추가 (`fallocate -l 4G /swapfile` ~ `swapon`)
- [ ] `free -h`로 Swap 4.0Gi 확인

### Phase 1 (1~2일): 기반 세팅

- [ ] Supabase 프로젝트 생성 + pgvector 활성화
- [ ] SQL Editor에서 7개 테이블 생성
- [ ] Supabase URL + service_role key → n8n Credential 등록
- [ ] Telegram 봇 생성 (BotFather) + n8n Credential 등록
- [ ] DeepSeek API Key 발급 + n8n Credential 등록
- [ ] GitHub 저장소 생성 (idea-vault)

### Phase 2 (2~3일): Open WebUI 설치 ★ v2.1 신규

- [ ] `docker run` 명령으로 Open WebUI 설치
- [ ] Traefik 라벨 추가: `chat.your-domain.com`
- [ ] 관리자 계정 생성 + ENABLE_SIGNUP=false 확인
- [ ] DeepSeek / OpenAI / Gemini API 연결 설정
- [ ] n8n Webhook URL Open WebUI Function에 등록
- [ ] Telegram 딥링크 URL 포맷 확정

### Phase 3 (2~3일): L1 수집 워크플로우 (WF 1)

- [ ] Telegram Trigger 설정
- [ ] IF 노드 (message.text null 체크) ← ★ v2.2
- [ ] Switch 노드 (정확한 명령어 패턴 분기)
- [ ] **Intent Classifier 선택**: Gemini Flash(기존 API 활용) 또는 Ollama(VPS 로컬) ← ★ v2.3 신규
- [ ] Ollama 선택 시: VPS에 Docker 컨테이너 실행 + qwen2.5:0.5b 모델 pull
- [ ] AI Agent: Intent Classifier 노드 구성 (Continue on Fail: ON)
- [ ] Code 노드: Intent 응답 파싱 + Fallback ("idea" fallback) ← ★ v2.3 신규
- [ ] Switch 노드: type 3분기 (idea / bad_command / noise) ← ★ v2.3 신규
- [ ] Telegram 응답 메시지 3종 작성 (완료 / 형식오류 안내 / 노이즈 안내) ← ★ v2.3 신규
- [ ] AI Agent + Structured Output Parser (DeepSeek) — idea 분기에만
- [ ] Supabase Insert (ideas + idea_events)
- [ ] 딥링크 URL 생성 Code 노드
- [ ] 3회 이상 연속 테스트 성공 → Active 전환

### Phase 4 (3~4일): Sub-WF 먼저 구축 (WF 4, WF 5) ★ v2.2 순서 변경

> WF4, WF5는 WF1, WF2, WF3에서 모두 호출하므로 먼저 구축한다.

- [ ] WF4: Cohere 임베딩 + idea_versions INSERT Sub-WF 구축
- [ ] WF5: 관계 탐지 Sub-WF 구축 (IF 2개 포함)
- [ ] WF1에서 Execute Sub-WF로 WF4, WF5 호출 연결
- [ ] pgvector 인덱스 활성화 확인
- [ ] search_ideas_semantic 함수 테스트

### Phase 5 (3~4일): L2 확장 연동 (WF 2)

- [ ] n8n Webhook `/webhook/idea-load` 구현
- [ ] Supabase 아이디어 조회 + System Prompt 주입
- [ ] n8n Webhook `/webhook/idea-save-l2` 구현
- [ ] idea_contents UPSERT + idea_versions INSERT
- [ ] idea_events INSERT (status_changed) ← ★ v2.2 강조
- [ ] Execute Sub-WF: WF4 임베딩 업데이트 호출 ← ★ v2.2 추가
- [ ] Telegram 승인 요청 발송
- [ ] "승인: {id}" 명령어 처리

### Phase 6 (4~6일): L3 고도화 (WF 3)

- [ ] OpenAI, Gemini Credential 등록
- [ ] Cohere API Key 등록
- [ ] 병렬 AI 검토 구조 (4개 병렬 Sub-WF 또는 Branch)
- [ ] 각 AI별 idea_ai_rounds INSERT ← ★ v2.2 명시
- [ ] Merge + Aggregate 노드 ← ★ v2.2 추가
- [ ] 종합 의견 GPT-4o 노드
- [ ] Open WebUI 결과 주입

### Phase 7 (5~7일): 브리프 + Dream Cycle + Open Loop (WF 6, 7, 9)

- [ ] WF6 브리프 생성 + Open WebUI 딥링크 포함
- [ ] WF6 idea_events INSERT (brief_generated) ← ★ v2.2 추가
- [ ] Schedule Trigger 설정 (매주 월요일 08:00)
- [ ] 6가지 점검 쿼리 작성 (Split In Batches)
- [ ] 긴급도 점수 계산 Code 노드
- [ ] 메시지 포맷팅 Code 노드 ← ★ v2.2 추가
- [ ] Notion 주간 브리핑 자동 생성
- [ ] "열린고리" 명령어 구현

### Phase 8 (지속): Passive Intake + 안정화 (WF 8)

- [ ] 에이전트 출력 자동 캡처
- [ ] Gmail 아이디어 후보 추출
- [ ] idea_events INSERT (auto_captured) ← ★ v2.2 추가
- [ ] 오류 처리 전면 보강
- [ ] Notion 대시보드 실시간 동기화
- [ ] 전체 워크플로우 부하 테스트

---

## 12. 핵심 운영 원칙 (v2.2 — 9가지)

1. **Telegram은 알림창, Open WebUI는 작업실**: L1 포착과 최종 승인은 Telegram, L2/L3 심화 작업은 Open WebUI에서.
2. **승인 없이는 저장 없다**: AI가 구조화해도 사용자 승인 전까지 확정 저장하지 않는다.
3. **이력은 절대 수정하지 않는다**: `idea_versions`, `idea_events`는 INSERT만. UPDATE/DELETE 금지.
4. **출처는 반드시 기록한다**: 모든 이벤트에 `actor`, `source_channel`, `interface`를 남긴다.
5. **토큰을 낭비하지 않는다**: 검색은 항상 Level 1부터. 필요할 때만 Level 2→3으로.
6. **Dream Cycle은 끄지 않는다**: 매주 자동 점검은 시스템의 면역 시스템.
7. **관계는 AI가 찾고 사람이 확인한다**: `idea_relations` 자동 탐지 결과는 제안이다.
8. **아이디어는 언제든 다시 살아날 수 있다**: `on_hold` 상태는 언제든 복귀 가능.
9. **시스템이 나를 위해 일해야 한다**: 사용자가 시스템 관리에 시간을 쓰는 구조는 실패다.

---

## 13. MemKraft 개념 대응표 (v2.2)

| MemKraft 개념 | 당신의 시스템 구현 | 주 인터페이스 |
|--------------|-------------------|--------------|
| Compiled Truth | `ideas` 테이블 현재 상태 | - |
| Timeline | `idea_versions` (append-only) | - |
| Source Attribution | `idea_events.actor` + `interface` 컬럼 | - |
| RESOLVER 분류 | n8n Switch + AI Agent L1 | Telegram |
| Backlink | `idea_relations` + WF 5 | 시스템 자동 |
| Dream Cycle | WF 9 Schedule Trigger | 시스템 자동 |
| Memory Tier (Core/Recall/Archival) | `level` (L1/L2/L3) + `status` | - |
| Progressive Disclosure | 3단계 Supabase 쿼리 | - |
| Meeting Brief | WF 6 (브리프 명령) | Telegram + Open WebUI |
| Open Loop Tracking | WF 7 (열린고리 명령) | Telegram |
| Passive Intake | WF 8 (에이전트/Gmail 자동 캡처) | 시스템 자동 |
| Deep Conversation | **Open WebUI** (L2/L3) | **Open WebUI** |

---

## 14. v2.2 정합성 변경 로그

| # | 변경 항목 | 변경 내용 | 영향 범위 |
|---|----------|----------|----------|
| 1 | INPUT LAYER | Open WebUI 추가, Slack 제거 (미구현) | 아키텍처, 흐름도 |
| 2 | OUTPUT LAYER | GitHub, Open WebUI 추가 | 아키텍처, 흐름도 |
| 3 | 테이블명 오타 | `ideas_relations` → `idea_relations` | 흐름도 |
| 4 | WF1 IF 노드 | 텍스트 존재 확인 IF 노드 명시 | WF1, n8n 다이어그램 |
| 5 | WF2 WF4 호출 | save 플로우에 WF4 임베딩 업데이트 호출 추가 | WF2, n8n 다이어그램 |
| 6 | WF2 idea_events | save 플로우에 idea_events INSERT 명시 | WF2 |
| 7 | WF3 Merge 노드 | Merge+Aggregate 노드 추가 명시 | WF3, n8n 다이어그램 |
| 8 | WF3 ai_rounds | 각 병렬 AI별 idea_ai_rounds INSERT 위치 명확화 | WF3 |
| 9 | WF4/WF5 독립 | Sub-workflow 독립 분리 원칙 강조 | WF4, WF5, 로드맵 |
| 10 | WF6 이벤트 | idea_events INSERT + Open WebUI 딥링크 명시 | WF6 |
| 11 | WF7 Code 노드 | 2번째 Code 노드(포맷팅) 역할 명시 | WF7 |
| 12 | WF8 이벤트 | idea_events INSERT (auto_captured) 명시 | WF8 |
| 13 | 로드맵 순서 | Phase 4를 WF4/WF5 먼저 구축으로 변경 | 로드맵 |
| 14 | source_channel | Slack 제거 (현재 미구현) | 스키마 |

---

## 15. v2.3 WF1 입력 안전성 변경 로그

| # | 변경 항목 | 변경 내용 | 영향 범위 |
|---|----------|----------|----------|
| 1 | WF1 Intent Classifier 추가 | Switch Default 분기 후 무료 LLM(Gemini Flash / Ollama)으로 입력 의도 3분류 | WF1 |
| 2 | WF1 3-way Split 구조 | "idea" / "bad_command" / "noise" 분기 신규 추가 | WF1 |
| 3 | WF1 Fallback 코드 | Intent Classifier 응답 파싱 실패 시 "idea"로 fallback 처리 | WF1 |
| 4 | WF1 Telegram 응답 분기 | 정상/형식오류/노이즈 3종 응답 메시지 분리 | WF1 |
| 5 | WF1 IF 노드 조건 강화 | message.text null 체크 명시 (사진·스티커 대응) | WF1 |
| 6 | Ollama 설치 가이드 추가 | VPS 내 로컬 분류기 옵션 문서화 | WF1, 환경구성 |
| 7 | Phase 3 로드맵 업데이트 | Intent Classifier 노드 구축 항목 추가 | 로드맵 |
