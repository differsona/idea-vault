# 작업 Context

이 파일은 Claude Code 세션 간 작업 맥락을 유지하기 위한 기록입니다.
새 작업 시작 전 반드시 이 파일을 확인하고, 작업 완료 후 업데이트하세요.

---

## n8n 워크플로우 현황

### 워크플로우 목록

| WF ID (n8n) | 이름 | 상태 |
|-------------|------|------|
| `965I1Bbtz4PKK90S` | WF1: L1 단순 수집 (intake_l1_telegram) | 활성 |
| `WbWfi3Hgbs5zJPVX` | WF2: L2 구조화 확장 (expand_l2_openwebui) | 활성 |
| `f4SfDuPE2drHK5ot` | WF3: L3 고도화 — 병렬 AI 교차 검토 (refine_l3_openwebui) | 활성 |
| `3tMmQIYHXGK5XHjZ` | WF4: 버전 저장 + 임베딩 업데이트 (version_save_workflow) | 활성 |
| `fdZlGLg4oBPeEhro` | WF5: 관계 자동 탐지 (idea_relation_detector) | 활성 |
| `cSGFOpJw4LWBU9D9` | WF6: 작업 브리프 생성 (idea_brief_on_demand) | 활성 |
| `6o3p8HUTL1Uzi2oI` | WF7: Open Loop Tracker (open_loop_tracker) | 활성 |
| `4HXrX8TViMKXna5r` | WF8: Passive Intake Pipeline (passive_intake_pipeline) | 활성 |
| `N4xRCsM17JRZ3FyY` | WF9: Dream Cycle Maintenance (dream_cycle_maintenance) | 활성 |

### SOP 파일 위치

모든 SOP는 `sop/` 디렉토리에 위치합니다.

| SOP 파일 | 대응 워크플로우 | 현재 버전 |
|----------|---------------|-----------|
| `sop/WF1_L1_수집_SOP_v2_3.md` | WF1 | v2.3.1 |
| `sop/WF2_L2_구조화확장_SOP.md` | WF2 | — |
| `sop/WF3_L3_고도화_SOP.md` | WF3 | — |
| `sop/WF4_버전저장_임베딩_SOP.md` | WF4 | v2.2.1 |
| `sop/WF5_관계탐지_SOP.md` | WF5 | — |
| `sop/WF6_브리프생성_SOP.md` | WF6 | — |
| `sop/WF7_OpenLoop_SOP.md` | WF7 | — |
| `sop/WF8_PassiveIntake_SOP.md` | WF8 | — |
| `sop/WF9_DreamCycle_SOP.md` | WF9 | — |

---

## 주요 참조 정보

### Supabase 테이블 구조 (핵심)

- **ideas**: `id`, `title`, `summary`, `level`, `status`, `tags`, `confidence`, `source_channel`, `current_version`, `embedding`, `created_at`, `updated_at`
- **idea_contents**: `idea_id`, `problem`, `target_user`, `core_value`, `solution`, `differentiator`, `risks`, `open_questions`, `next_actions`
- **idea_versions**: `id`, `idea_id`, `version_no`, `content_snapshot` (JSONB), `change_reason`, `changed_by`, `interface_used`, `created_at` (DEFAULT NOW())
- **idea_events**: `id`, `idea_id`, `event_type`, `to_status`, `actor`, `interface`, `created_at`

### n8n 표현식 주의사항

- Supabase 노드 이후 `$json`은 해당 노드의 **응답 row**로 교체됨 → 이전 데이터는 노드명 명시 참조 필요
- `idea_versions` 테이블은 **append-only** — UPDATE 절대 금지
- `created_at`에 `NOW()` 문자열 사용 금지 → `{{ new Date().toISOString() }}` 사용
- n8n Supabase 노드의 `fieldsUi.fieldValues` 배열에서 `fieldId` 누락 시 해당 컬럼이 업데이트되지 않음

### Credentials

| 서비스 | Credential ID |
|--------|--------------|
| Supabase | `tRsIjBjf18MyDG33` |
| Telegram | `4gjTlJ5D09UGrusa` |
| DeepSeek | `RIH00qQ7fPvuYaWv` |
| Google Gemini | `1y87LfUvd3QG5CQW` |
