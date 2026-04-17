# 작업 로그

append-only 파일입니다. 항목을 수정하거나 삭제하지 마세요.
새 작업이 완료될 때마다 최신 항목을 **위에** 추가합니다.

---

## 2026-04-15

### [SYNC] workflow_v1.md — WF1·WF4 변경사항 동기화
- **대상 파일**: `workflow_v1.md`
- **WF1 반영** (10곳):
  - 승인/보류/무시 UPDATE 3개: `dataToSend: "defineBelow"` 추가, `fieldId: "status"` 추가
  - ideas INSERT: `dataToSend: "defineBelow"` 추가, 전체 필드에 `fieldId` 추가, `created_at` 필드 신규 추가
  - idea_events INSERT: `dataToSend: "defineBelow"` 추가, 전체 필드 재매핑 (`idea_id` 참조 수정, `event_type` 추가, `fieldId` 복원)
- **WF4 반영** (6곳):
  - Code 노드명: `"Code: 스냅샷 생성"` → `"Code Node: 스냅샷 JSON 생성"`
  - HTTP body, UPDATE 조건·필드, Connections 키: 새 노드명으로 참조 업데이트

### [SETUP] workflow_v1.md 활용 방안 정립 + CLAUDE.md 반영
- workflow_v1.md를 단일 진실 공급원(Single Source of Truth)으로 정의
- 복구·diff 검토·신규 WF 개발 참고·코드 리뷰 용도 명시
- CLAUDE.md에 n8n 수정 시 workflow_v1.md 동기화 필수 규칙 추가

---

## 2026-04-15

### [WF1] Supabase 노드 5개 — DB 정합성 수정 (SOP v2.3.1)
- **수정 노드**: `Supabase: 승인 UPDATE`, `Supabase: 보류 UPDATE`, `Supabase: 무시 UPDATE`, `Supabase: ideas INSERT`, `Supabase: idea_events INSERT`
- **변경 내용**:
  - 승인/보류/무시 UPDATE 3개: `fieldId: "status"` 누락 → 추가 (status 컬럼이 실제로 업데이트되지 않던 버그)
  - ideas INSERT: `created_at` 필드 누락 → `{{ $json.created_at }}` 추가
  - idea_events INSERT: 필드 매핑 전면 재구성
    - `idea_id`: `$json.idea_id` (undefined) → `$node["Supabase: ideas INSERT"].json.id`
    - `event_type: "created"` 필드 신규 추가
    - `actor`, `interface` 필드에 `fieldId` 복원
- **원인**: ideas 테이블 INSERT 응답의 PK 컬럼명은 `id`이며 `idea_id`가 아님

### [WF4] Code 노드명 + 참조 표현식 수정 (SOP v2.2.1)
- **수정 노드**: `Code Node: 스냅샷 JSON 생성`, `HTTP: Cohere 임베딩 생성`, `Supabase: ideas UPDATE (embedding)`
- **변경 내용**:
  - Code 노드명: `"Code: 스냅샷 생성"` → `"Code Node: 스냅샷 JSON 생성"`
  - HTTP Request body: `$('Code: 스냅샷 생성')` → `$('Code Node: 스냅샷 JSON 생성')`
  - ideas UPDATE 조건·current_version 참조: 동일하게 노드명 업데이트
  - Connections 객체: 변경된 노드명 기준으로 재매핑
- **원인**: idea_versions INSERT 이후 `$json`이 Supabase 응답으로 교체되므로 `embed_input`, `idea_id`, `version_no`를 Code 노드명으로 명시 참조해야 함

### [SETUP] context.md, log.md, CLAUDE.md 초기 구성
- context.md 신규 생성 (워크플로우 ID 목록, SOP 매핑, 테이블 구조, Credentials)
- log.md 신규 생성 (본 파일)
- CLAUDE.md에 context.md, log.md 참조 안내 추가
