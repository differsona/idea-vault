# WF4: 버전 저장 + 임베딩 업데이트 SOP
**워크플로우 ID**: `version_save_workflow`
**버전**: v2.2.1 | **최종 수정**: 2026-04-14

> v2.2.1 변경 내용: Supabase 데이터 정합성 수정 —
> ① 3-3 Code Node 노드명 명시 (이후 노드들의 참조 기준),
> ② 3-4 `idea_versions INSERT` > `created_at: NOW()` → `{{new Date().toISOString()}}` 수정,
> ③ 3-5 Cohere API body > `embed_input` 참조 수정 (idea_versions 응답엔 해당 필드 없음),
> ④ 3-6 `ideas UPDATE` 조건·필드 참조 수정 (Cohere 응답엔 `idea_id`·`version_no` 없음)

---

## 1. 개요

| 항목 | 내용 |
|------|------|
| **목적** | 아이디어 버전 스냅샷 저장 및 Cohere 벡터 임베딩 생성·업데이트 |
| **트리거** | Execute Sub-Workflow 노드로 호출 (직접 트리거 없음) |
| **주 인터페이스** | 시스템 내부 (사용자 노출 없음) |
| **호출 워크플로우** | WF1, WF2, WF3 |
| **핵심 원칙** | ★ v2.2: 반드시 독립 Sub-workflow로 분리. 재사용성 보장. |

---

## 2. 노드 흐름도

```
[Execute Sub-Workflow 노드로 호출됨]
  input: { idea_id }
    │
    ▼
[Supabase: 현재 ideas + idea_contents 조회]
    │
    ▼
[Code Node: 스냅샷 JSON 생성]
    │
    ▼
[Supabase: idea_versions INSERT]
    │
    ▼
[HTTP Request: Cohere API — 임베딩 생성]
  model: embed-multilingual-v3.0
  input: title + summary
    │
    ▼
[Supabase: ideas UPDATE]
  embedding = 벡터값 (1024차원)
```

---

## 3. 노드별 상세 설명

### 3-1. 호출 인터페이스 (Sub-Workflow 진입점)
- **트리거 방식**: n8n Execute Sub-Workflow 노드
- **입력 데이터**:
```json
{
  "idea_id": "uuid-here"
}
```
- **호출 워크플로우**:
  - WF1: L1 수집 완료 후
  - WF2: L2 저장 완료 후 ★ v2.2 추가
  - WF3: L3 교차 검토 완료 후

---

### 3-2. Supabase: ideas + idea_contents 조회
- **노드 타입**: Supabase (보라색)
- **작업**: Execute Query
- **쿼리**:
```sql
SELECT
  i.id, i.title, i.summary, i.level, i.status,
  i.tags, i.current_version, i.confidence,
  c.problem, c.target_user, c.core_value,
  c.solution, c.differentiator, c.risks,
  c.open_questions, c.next_actions
FROM ideas i
LEFT JOIN idea_contents c ON c.idea_id = i.id
WHERE i.id = '{{$json.idea_id}}'
```

---

### 3-3. Code Node: 스냅샷 JSON 생성
- **노드 타입**: Code (파란색)
- **노드명**: `"Code Node: 스냅샷 JSON 생성"` ← 이후 노드들이 이 이름으로 참조하므로 반드시 일치시킨다.
- **역할**: 현재 아이디어 전체 상태를 불변(append-only) 스냅샷으로 직렬화

```javascript
const idea = $json;

const snapshot = {
  title: idea.title,
  summary: idea.summary,
  level: idea.level,
  status: idea.status,
  tags: idea.tags,
  confidence: idea.confidence,
  contents: {
    problem: idea.problem,
    target_user: idea.target_user,
    core_value: idea.core_value,
    solution: idea.solution,
    differentiator: idea.differentiator,
    risks: idea.risks,
    open_questions: idea.open_questions,
    next_actions: idea.next_actions
  },
  snapshot_at: new Date().toISOString()
};

// 임베딩용 텍스트 (title + summary 결합)
const embedInput = `${idea.title}. ${idea.summary || ''}`.trim();

return {
  idea_id: idea.id,
  version_no: (idea.current_version || 1) + 1,
  content_snapshot: snapshot,
  embed_input: embedInput
};
```

---

### 3-4. Supabase: idea_versions INSERT
- **노드 타입**: Supabase (보라색)
- **테이블**: `idea_versions`
- **작업**: INSERT (append-only — 절대 UPDATE 금지)
- **매핑 필드**:

| 컬럼 | 값 |
|------|----|
| `idea_id` | `{{$json.idea_id}}` |
| `version_no` | `{{$json.version_no}}` |
| `content_snapshot` | `{{$json.content_snapshot}}` (JSONB) |
| `change_reason` | 자동 생성 (호출 WF 기준) |
| `changed_by` | `system` |
| `interface_used` | 호출 WF 기준 (`telegram` / `open_webui`) |

> **주의**: `idea_versions` 테이블은 append-only이다. 기존 레코드를 절대 수정하지 않는다.
> `created_at`은 스키마 DEFAULT(`NOW()`)가 자동 적용되므로 별도 매핑 불필요.
> n8n Supabase 노드 매핑 필드에 `NOW()` 문자열을 입력하면 SQL 함수가 아닌
> 리터럴 문자열 `"NOW()"`로 삽입되므로 반드시 제거한다.
>
> 이 시점의 `$json`은 Code Node(3-3) 출력이므로 `idea_id`, `version_no`,
> `content_snapshot` 모두 직접 참조 가능하다.

---

### 3-5. HTTP Request: Cohere API — 임베딩 생성
- **노드 타입**: HTTP Request (하늘색)
- **메서드**: POST
- **URL**: `https://api.cohere.ai/v1/embed`
- **헤더**:
  - `Authorization: Bearer {{$env.COHERE_API_KEY}}`
  - `Content-Type: application/json`
- **바디**:
```json
{
  "model": "embed-multilingual-v3.0",
  "texts": ["{{$node["Code Node: 스냅샷 JSON 생성"].json.embed_input}}"],
  "input_type": "search_document"
}
```
- **응답**: 1024차원 벡터 배열

> ⚠️ **참조 이유**: `idea_versions INSERT` 이후 `$json`은 Supabase가 반환한
> `idea_versions` 행으로 교체된다. `embed_input`은 해당 테이블의 컬럼이 아니므로
> `$json.embed_input`은 `undefined`가 된다.
> Code Node(3-3)를 **노드명으로 명시적 참조**해야 한다.

---

### 3-6. Supabase: ideas UPDATE (embedding 저장)
- **노드 타입**: Supabase (보라색)
- **테이블**: `ideas`
- **작업**: UPDATE
- **조건**: `id = {{$node["Code Node: 스냅샷 JSON 생성"].json.idea_id}}`
- **업데이트 필드**:

| 컬럼 | 값 |
|------|----|
| `embedding` | `{{$json.embeddings[0]}}` (vector 타입, 1024차원) |
| `current_version` | `{{$node["Code Node: 스냅샷 JSON 생성"].json.version_no}}` |
| `updated_at` | `{{new Date().toISOString()}}` |

> ⚠️ **참조 이유**: Cohere API 응답(`$json`)에는 `embeddings` 배열만 있고
> `idea_id`·`version_no`는 없다.
> - **조건** (`id =`): Cohere 응답 이후 컨텍스트가 교체되므로 Code Node를 명시 참조
> - **`current_version`**: 동일 이유로 Code Node 명시 참조
> - **`updated_at`**: SQL `NOW()`는 n8n에서 리터럴 문자열로 처리됨 →
>   `{{new Date().toISOString()}}` 사용
> - **`embedding`**: Cohere 응답의 `embeddings[0]`은 `$json`에서 직접 참조 가능 ✅

---

## 4. 임베딩 모델 사양

| 항목 | 내용 |
|------|------|
| **모델** | `embed-multilingual-v3.0` |
| **차원** | 1024 |
| **언어** | 한국어 포함 다국어 지원 |
| **입력 최대 길이** | 512 토큰 |
| **입력 구성** | `{title}. {summary}` |

---

## 5. 재사용 패턴

이 워크플로우는 3개의 상위 WF에서 동일하게 호출된다.

```
WF1 (L1 수집 완료)  ──→  Execute Sub-WF: WF4
WF2 (L2 저장 완료)  ──→  Execute Sub-WF: WF4
WF3 (L3 검토 완료)  ──→  Execute Sub-WF: WF4
```

독립 분리의 이유: 임베딩 로직 변경 시 WF4 한 곳만 수정하면 모든 호출 지점에 반영된다.

---

## 6. 오류 처리

| 오류 상황 | 처리 방법 |
|-----------|----------|
| Cohere API 실패 | 재시도 3회 → 임베딩 NULL 유지, 버전만 저장 |
| Supabase INSERT 실패 | 재시도 2회 → 실패 로그 기록 |
| 빈 embed_input | 기본값: `{title}` 만 사용 |

---

## 7. 환경 변수

| 변수 | 설명 |
|------|------|
| `COHERE_API_KEY` | Cohere API 키 |
| `SUPABASE_URL` | Supabase 프로젝트 URL |
| `SUPABASE_KEY` | Supabase Service Role Key |
