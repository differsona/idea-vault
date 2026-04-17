# WF9: Dream Cycle 자동 유지보수 SOP
**워크플로우 ID**: `dream_cycle_maintenance`
**버전**: v2.2 | **최종 수정**: 2026-04-12

---

## 1. 개요

| 항목 | 내용 |
|------|------|
| **목적** | 매주 아이디어 저장소를 점검하여 방치된 항목 알림 + 주간 브리핑 생성 |
| **트리거** | Schedule — 매주 월요일 08:00 (KST) |
| **주 인터페이스** | 시스템 자동 → Telegram + Notion |
| **점검 항목** | 6가지 배치 쿼리 (BQ1~BQ6) 병렬 실행 |

---

## 2. 노드 흐름도

```
[Schedule Trigger: 매주 월요일 08:00]
    │
    ▼
[Split In Batches: 6가지 점검 병렬 실행]
    │
    ├─ BQ1: inbox 7일 이상 방치
    ├─ BQ2: L1 organized 14일 이상 미확장
    ├─ BQ3: AI 라운드 3회 이상, 미승인
    ├─ BQ4: 중복 의심 탐지
    ├─ BQ5: AI 라운드 10회 초과 (압축 필요)
    └─ BQ6: 주간 브리핑 생성
    │
    ▼  (각 배치 독립 실행)
[각 BQ → IF → 조건 충족 시 → Telegram 알림 또는 Notion 게시]
```

---

## 3. Schedule Trigger 설정

- **노드 타입**: Schedule Trigger (빨간색)
- **Cron 표현식**: `0 8 * * 1` (매주 월요일 08:00)
- **타임존**: `Asia/Seoul`
- **실행 모드**: 단일 실행 (중복 방지)

---

## 4. BQ1: inbox 7일 이상 방치 알림

### 쿼리
```sql
SELECT id, title, status, confidence, created_at,
  EXTRACT(DAY FROM NOW() - created_at)::int AS days_in_inbox
FROM ideas
WHERE status = 'inbox'
  AND created_at < NOW() - INTERVAL '7 days'
ORDER BY created_at ASC
```

### IF 조건
- `{{$json.length}} > 0` → TRUE: 알림 발송

### Telegram 알림
```
⏰ inbox 7일 이상 방치 ({N}개)

{제목1} — {N}일째
{제목2} — {N}일째

👉 확장하거나 보류 처리하세요.
브리프: {id} 로 빠른 조회 가능
```

---

## 5. BQ2: L1 organized 14일 이상 미확장

### 쿼리
```sql
SELECT id, title, status, level, updated_at,
  EXTRACT(DAY FROM NOW() - updated_at)::int AS days_stale
FROM ideas
WHERE status = 'organized'
  AND level = 'L1'
  AND updated_at < NOW() - INTERVAL '14 days'
ORDER BY updated_at ASC
```

### IF 조건
- `{{$json.length}} > 0` → TRUE: 알림 발송

### Telegram 알림
```
📦 L1 정리 후 14일 이상 미확장 ({N}개)

{제목1} — {N}일째 대기
{제목2} — {N}일째 대기

👉 Open WebUI에서 L2 확장을 시작하세요:
{webChatUrl}?idea_id={id}&mode=expand
```

---

## 6. BQ3: AI 라운드 3회 이상, 미승인

### 쿼리
```sql
SELECT i.id, i.title, i.status, i.level,
  COUNT(r.id) AS round_count,
  MAX(r.created_at) AS last_round_at
FROM ideas i
JOIN idea_ai_rounds r ON r.idea_id = i.id
WHERE i.status NOT IN ('approved', 'finalized', 'rejected', 'on_hold')
GROUP BY i.id, i.title, i.status, i.level
HAVING COUNT(r.id) >= 3
ORDER BY round_count DESC
```

### IF 조건
- `{{$json.length}} > 0` → TRUE: 알림 발송

### Telegram 알림
```
🔄 AI 검토 3회 이상, 아직 미승인 ({N}개)

{제목1} — {round_count}회 검토
{제목2} — {round_count}회 검토

👉 충분히 검토되었습니다. 승인 또는 보류를 결정하세요:
승인: {id}  /  보류: {id}
```

---

## 7. BQ4: 중복 의심 탐지

### 과정
1. **쿼리**: 최근 90일 아이디어 중 embedding이 있는 항목 전체 조회
2. **IF**: 아이디어 수 ≥ 5 (비교 가능한 최소 수량)
3. **AI Agent**: DeepSeek으로 중복 쌍 탐지

```sql
SELECT id, title, summary, embedding
FROM ideas
WHERE embedding IS NOT NULL
  AND status NOT IN ('rejected', 'finalized')
  AND created_at >= NOW() - INTERVAL '90 days'
```

### AI Agent 프롬프트
```
다음 아이디어 목록에서 중복 또는 매우 유사한 쌍을 탐지하세요.
코사인 유사도가 0.85 이상이거나, 제목/요약이 매우 유사한 쌍을 찾아
JSON 배열로 반환하세요.

반환 형식:
[{
  "idea_a": { "id": "...", "title": "..." },
  "idea_b": { "id": "...", "title": "..." },
  "similarity": 0.90,
  "reason": "두 아이디어가 유사한 이유"
}]
```

### IF 조건
- 중복 쌍 배열이 비어있지 않음 → TRUE: 알림 발송

### Telegram 알림
```
🔍 중복 의심 아이디어 발견 ({N}쌍)

{제목A} ↔ {제목B}
유사도: {similarity}
이유: {reason}

👉 하나를 병합하거나 관계를 명확히 하세요.
브리프: {id_a}  /  브리프: {id_b}
```

---

## 8. BQ5: AI 라운드 10회 초과 (압축 필요)

### 쿼리
```sql
SELECT i.id, i.title, i.level,
  COUNT(r.id) AS round_count
FROM ideas i
JOIN idea_ai_rounds r ON r.idea_id = i.id
WHERE i.status NOT IN ('rejected', 'finalized')
GROUP BY i.id, i.title, i.level
HAVING COUNT(r.id) > 10
```

### IF 조건
- `{{$json.length}} > 0` → TRUE: 알림 발송

### Telegram 알림
```
📚 AI 검토 10회 초과 — 압축 권장 ({N}개)

{제목1} — {round_count}회 누적
{제목2} — {round_count}회 누적

👉 오래된 AI 라운드를 정리하고 핵심만 남기세요.
Open WebUI에서 "압축" 명령을 실행하세요.
```

> **압축 의미**: 과거 AI 라운드 중 핵심 인사이트만 추출하여 요약 저장 후, 나머지 raw 라운드를 아카이브 처리한다.

---

## 9. BQ6: 주간 브리핑 생성

### 과정
1. **쿼리**: 지난 7일간 생성/변경된 아이디어 전체 조회

```sql
SELECT i.*, c.problem, c.core_value
FROM ideas i
LEFT JOIN idea_contents c ON c.idea_id = i.id
WHERE i.updated_at >= NOW() - INTERVAL '7 days'
   OR i.created_at >= NOW() - INTERVAL '7 days'
ORDER BY i.updated_at DESC
```

2. **IF**: 변동 아이디어 수 ≥ 1 → 브리핑 생성

3. **AI Agent**: `gpt-4o-mini` — 주간 브리핑 작성

**AI 프롬프트**:
```
지난 1주간 아이디어 현황을 분석하여 주간 브리핑을 작성하세요.

포함 항목:
1. 이번 주 요약 (신규/변경/승인 수)
2. 주목할 만한 아이디어 TOP 3
3. 정체 중인 고위험 아이디어
4. 이번 주 권장 액션 3가지
5. 전체 현황 통계

톤: 코치처럼 동기부여하는 방식으로
```

4. **출력**: Telegram + Notion 동시 전송

### Telegram 출력
```
📊 주간 아이디어 브리핑
(2026-04-13 기준)

📈 이번 주 요약
  신규: {N}개 | 변경: {N}개 | 승인: {N}개

⭐ 주목할 아이디어 TOP 3
  1. {제목} — {이유}
  2. {제목} — {이유}
  3. {제목} — {이유}

⚠️ 정체 중 고위험
  {제목} — {N}일 대기 중

✅ 이번 주 권장 액션
  1. ...
  2. ...
  3. ...

📊 전체 현황
  L1: {N}개 | L2: {N}개 | L3: {N}개
  완료: {N}개 | 보류: {N}개
```

### Notion 출력
- **노드 타입**: Notion Create Page (노란색)
- **대상 DB**: 아이디어 관리 Notion 데이터베이스
- **페이지 제목**: `주간 브리핑 — {날짜}`
- **콘텐츠**: 전체 브리핑 텍스트

---

## 10. 전체 점검 배치 요약

| BQ | 점검 항목 | 조건 | 액션 |
|----|----------|------|------|
| **BQ1** | inbox 7일 방치 | created_at < 7일 전 | Telegram 알림 |
| **BQ2** | L1 organized 14일 미확장 | updated_at < 14일 전 | Telegram + 딥링크 |
| **BQ3** | AI 3회 이상, 미승인 | round_count >= 3 | Telegram 승인 촉구 |
| **BQ4** | 중복 의심 탐지 | AI Agent 탐지 | Telegram 병합 권고 |
| **BQ5** | AI 10회 초과 (압축 필요) | round_count > 10 | Telegram 압축 권고 |
| **BQ6** | 주간 브리핑 생성 | 항상 실행 | Telegram + Notion |

---

## 11. 오류 처리

| 오류 상황 | 처리 방법 |
|-----------|----------|
| 특정 BQ 실패 | 해당 BQ 건너뜀, 나머지 계속 실행 |
| AI Agent 타임아웃 | 기본 요약 텍스트로 대체 |
| Notion API 실패 | Telegram만 전송, 오류 로그 |
| 스케줄 중복 실행 | n8n 워크플로우 잠금으로 방지 |

---

## 12. 환경 변수

| 변수 | 설명 |
|------|------|
| `TELEGRAM_BOT_TOKEN` | Telegram Bot 토큰 |
| `SUPABASE_URL` | Supabase 프로젝트 URL |
| `SUPABASE_KEY` | Supabase Service Role Key |
| `OPENAI_API_KEY` | OpenAI API 키 (gpt-4o-mini) |
| `DEEPSEEK_API_KEY` | DeepSeek API 키 (BQ4 중복 탐지) |
| `NOTION_API_KEY` | Notion Integration 토큰 |
| `NOTION_DB_ID` | 주간 브리핑 저장 Notion DB ID |
| `DOMAIN` | Open WebUI 도메인 |
