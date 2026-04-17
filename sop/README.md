# n8n 워크플로우 SOP 인덱스
**버전**: v2.2 | **기준 문서**: `idea_workflow_project_guide_v2_2.md` + `n8n_node_diagram_v2_2.svg`

---

## 워크플로우 목록

| 파일 | WF ID | 트리거 | 역할 |
|------|-------|--------|------|
| [WF1_L1_수집_SOP.md](WF1_L1_수집_SOP.md) | `intake_l1_telegram` | Telegram 메시지 | L1 아이디어 수집·분류 |
| [WF2_L2_구조화확장_SOP.md](WF2_L2_구조화확장_SOP.md) | `expand_l2_openwebui` | Webhook (Open WebUI) | L2 구조화 확장 연동 |
| [WF3_L3_고도화_SOP.md](WF3_L3_고도화_SOP.md) | `refine_l3_openwebui` | Webhook / Telegram | 4개 AI 병렬 교차 검토 |
| [WF4_버전저장_임베딩_SOP.md](WF4_버전저장_임베딩_SOP.md) | `version_save_workflow` | Sub-WF 호출 | 버전 스냅샷 + 임베딩 저장 |
| [WF5_관계탐지_SOP.md](WF5_관계탐지_SOP.md) | `idea_relation_detector` | Sub-WF 호출 | 아이디어 간 관계 자동 탐지 |
| [WF6_브리프생성_SOP.md](WF6_브리프생성_SOP.md) | `idea_brief_on_demand` | Telegram "브리프:" | 즉시 브리프 조회 생성 |
| [WF7_OpenLoop_SOP.md](WF7_OpenLoop_SOP.md) | `open_loop_tracker` | Telegram "열린고리" | 미완료 아이디어 현황 조회 |
| [WF8_PassiveIntake_SOP.md](WF8_PassiveIntake_SOP.md) | `passive_intake_pipeline` | Telegram💡 / Gmail | 자동 아이디어 캡처 |
| [WF9_DreamCycle_SOP.md](WF9_DreamCycle_SOP.md) | `dream_cycle_maintenance` | Schedule (월요일 08:00) | 주간 자동 유지보수 |

---

## 워크플로우 의존 관계

```
WF1 ──→ WF4 (Sub-WF: 임베딩)
WF1 ──→ WF5 (Sub-WF: 관계 탐지)
WF1 ──→ WF6 (명령어 분기)
WF1 ──→ WF7 (명령어 분기)
WF2 ──→ WF4 (Sub-WF: 임베딩) ★ v2.2
WF3 ──→ WF4 (Sub-WF: 임베딩)
```

## 노드 색상 범례

| 색상 | 노드 유형 |
|------|----------|
| 🔴 빨간색 | Trigger (Telegram, Webhook, Schedule, Gmail) |
| 🔵 파란색 | Logic · Code · IF · Switch |
| 🟢 초록색 | AI Agent |
| 🟣 보라색 | Database (Supabase) |
| 🟡 노란색 | Output (Telegram, Notion) |
| 🩵 하늘색 | HTTP / API |
| 🩷 분홍색 | Execute Sub-WF |
