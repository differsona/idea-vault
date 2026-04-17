# WF7: Open Loop Tracking SOP
**워크플로우 ID**: `open_loop_tracker`
**버전**: v2.2 | **최종 수정**: 2026-04-12

---

## 1. 개요

| 항목 | 내용 |
|------|------|
| **목적** | 미완료 상태로 방치된 아이디어 현황을 긴급도 순으로 조회 |
| **트리거** | Telegram 메시지 `"열린고리"` |
| **주 인터페이스** | Telegram |
| **핵심 변경** | ★ v2.2: 메시지 포맷팅 전용 Code 노드 역할 명시 (2번째 Code 노드) |

---

## 2. 노드 흐름도

```
[Telegram Trigger: "열린고리"]
    │
    ▼
[Supabase Execute: 미완료 아이디어 조회]
  WHERE status NOT IN ('finalized', 'on_hold', 'rejected')
  ORDER BY level DESC, updated_at ASC
    │
    ▼
[Code Node 1: 긴급도 점수 계산]
  urgency = stale_days × 0.5 + confidence × 5
           + (L3: +20, L2: +10, L1: +0)
    │
    ▼
[Code Node 2: Telegram 메시지 포맷팅]  ★ v2.2 명시
    │
    ▼
[Telegram: 열린 고리 현황 전송]
```

---

## 3. 노드별 상세 설명

### 3-1. Telegram Trigger
- **노드 타입**: Telegram Trigger (빨간색)
- **감지 조건**: 메시지가 정확히 `열린고리` 와 일치
- **패턴**: `^열린고리$`

---

### 3-2. Supabase Execute: 미완료 아이디어 조회
- **노드 타입**: Supabase (보라색)
- **작업**: Execute Query
- **쿼리**:
```sql
SELECT
  id,
  title,
  level,
  status,
  confidence,
  created_at,
  updated_at,
  EXTRACT(DAY FROM NOW() - updated_at)::int AS stale_days
FROM ideas
WHERE status NOT IN ('finalized', 'on_hold', 'rejected')
ORDER BY
  CASE level WHEN 'L3' THEN 1 WHEN 'L2' THEN 2 ELSE 3 END,
  updated_at ASC
LIMIT 20
```

---

### 3-3. Code Node 1: 긴급도 점수 계산
- **노드 타입**: Code (파란색)
- **역할**: 각 아이디어에 긴급도 점수를 부여하여 우선순위 결정

```javascript
const ideas = $input.all().map(item => {
  const idea = item.json;
  const staleDays = idea.stale_days || 0;
  const confidence = idea.confidence || 1;

  // 레벨 보너스
  const levelBonus = idea.level === 'L3' ? 20
                   : idea.level === 'L2' ? 10
                   : 0;

  const urgencyScore = (staleDays * 0.5) + (confidence * 5) + levelBonus;

  return {
    ...idea,
    urgency_score: Math.round(urgencyScore),
    urgency_label: urgencyScore >= 30 ? '🔴'
                 : urgencyScore >= 15 ? '🟡'
                 : '⚪'
  };
});

// 긴급도 내림차순 정렬
return ideas.sort((a, b) => b.urgency_score - a.urgency_score);
```

**긴급도 공식**:
```
urgency = (stale_days × 0.5) + (confidence × 5) + level_bonus

level_bonus:
  L3 = +20
  L2 = +10
  L1 = +0

긴급도 라벨:
  🔴 30점 이상  — 즉시 처리 권장
  🟡 15~29점    — 이번 주 내 처리
  ⚪ 14점 이하  — 여유 있음
```

---

### 3-4. Code Node 2: Telegram 메시지 포맷팅 ★ v2.2
- **노드 타입**: Code (파란색)
- **역할**: 긴급도 정렬된 아이디어를 Telegram 표시용 텍스트로 변환

```javascript
const ideas = $input.all().map(i => i.json);
const total = ideas.length;

if (total === 0) {
  return [{
    message: '✅ 열린 고리가 없습니다. 모든 아이디어가 처리되었습니다!'
  }];
}

// 레벨별 분류
const l3 = ideas.filter(i => i.level === 'L3');
const l2 = ideas.filter(i => i.level === 'L2');
const l1 = ideas.filter(i => i.level === 'L1');

// Top 3 긴급 항목
const top3 = ideas.slice(0, 3);

let msg = `🔓 열린 고리 (${total}개)\n\n`;

if (l3.length > 0) {
  msg += `🔴 L3 고도화 단계:\n`;
  l3.forEach(i => {
    msg += `  ${i.urgency_label} ${i.title} — ${i.stale_days}일째 대기\n`;
  });
  msg += '\n';
}

if (l2.length > 0) {
  msg += `🟡 L2 확장 단계:\n`;
  l2.forEach(i => {
    msg += `  ${i.urgency_label} ${i.title} — ${i.stale_days}일째 대기\n`;
  });
  msg += '\n';
}

if (l1.length > 0) {
  msg += `⚪ L1 수집 단계:\n`;
  l1.forEach(i => {
    msg += `  ${i.urgency_label} ${i.title} — ${i.stale_days}일째 대기\n`;
  });
  msg += '\n';
}

msg += `⚡ 가장 긴급한 항목:\n`;
top3.forEach((i, idx) => {
  msg += `${idx + 1}. ${i.title} (점수: ${i.urgency_score})\n`;
});

return [{ message: msg, chat_id: $json.chat_id }];
```

---

### 3-5. Telegram: 결과 전송
- **노드 타입**: Telegram (노란색)
- **메시지 예시**:
```
🔓 열린 고리 (7개)

🔴 L3 고도화 단계:
  🔴 AI 독서 앱 — 21일째 대기
  🟡 구독 서비스 플랫폼 — 10일째 대기

🟡 L2 확장 단계:
  🟡 커뮤니티 기능 — 8일째 대기
  ⚪ 알림 시스템 — 3일째 대기

⚪ L1 수집 단계:
  ⚪ 마케팅 자동화 아이디어 — 2일째 대기
  ⚪ API 연동 서비스 — 1일째 대기

⚡ 가장 긴급한 항목:
1. AI 독서 앱 (점수: 47)
2. 구독 서비스 플랫폼 (점수: 28)
3. 커뮤니티 기능 (점수: 19)
```

---

## 4. 긴급도 점수 기준표

| 상황 | 점수 증가 요인 |
|------|--------------|
| 오래 방치 | stale_days × 0.5 (30일이면 +15점) |
| 높은 구체성 | confidence × 5 (5점이면 +25점) |
| L3 단계 | +20점 고정 |
| L2 단계 | +10점 고정 |
| L1 단계 | +0점 |

---

## 5. 상태 필터 정의

| 포함 (열린 고리) | 제외 (닫힌 고리) |
|-----------------|----------------|
| `inbox` | `finalized` |
| `organized` | `on_hold` |
| `expanding` | `rejected` |
| `l2_ready` | |
| `refining` | |
| `l3_ready` | |
| `approved` | |

---

## 6. 오류 처리

| 오류 상황 | 처리 방법 |
|-----------|----------|
| 아이디어 없음 | "✅ 모든 아이디어가 처리되었습니다!" 전송 |
| Supabase 연결 실패 | "⚠️ 데이터 조회 중 오류가 발생했습니다." 전송 |
| 20개 초과 | 상위 20개만 표시, "외 N개..." 추가 |

---

## 7. 환경 변수

| 변수 | 설명 |
|------|------|
| `TELEGRAM_BOT_TOKEN` | Telegram Bot 토큰 |
| `SUPABASE_URL` | Supabase 프로젝트 URL |
| `SUPABASE_KEY` | Supabase Service Role Key |
