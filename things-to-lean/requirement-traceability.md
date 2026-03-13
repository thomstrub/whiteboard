# Requirement Traceability Matrix

## Functional Requirement Mapping

| Requirement | Intent | Primary Artifact(s) | Validation Signal |
|---|---|---|---|
| FR-001 | Structured Go learning path | `go.md`, `guide-quality-checklist.md` | >=12 topics and >=3 exercises present |
| FR-002 | Structured GraphQL learning path | `graphql.md`, `guide-quality-checklist.md` | >=12 topics and >=3 exercises present |
| FR-003 | Whiteboard use-case clarity | `whiteboard-app-plan.md` | Actors, goals, and primary flows are explicit |
| FR-004 | MVP boundary clarity | `whiteboard-mvp-scope.md` | In-scope and out-of-scope sections are explicit |
| FR-005 | Data/event lifecycle understanding | `whiteboard-data-flows.md` | Object lifecycle and event timeline documented |
| FR-006 | Phased execution plan | `whiteboard-milestones.md` | >=4 milestones with completion checks |
| FR-007 | Real-time architecture choices | `whiteboard-architecture.md` | Subscriptions, guest sessions, LWW documented |
| FR-008 | Deterministic conflict handling | `conflict-acceptance.md` | Winner logic and expected outcomes documented |
| FR-009 | Learning-to-execution mapping | `milestone-topic-map.md`, `milestone-outcomes.md` | Every milestone has Go + GraphQL links and outcomes |

## Final Requirement-to-Artifact Validation

| Requirement | Artifact Coverage | Status | Notes |
|---|---|---|---|
| FR-001 | `go.md`, `guide-quality-checklist.md` | PASS | Topic tiers + exercises + pitfalls included |
| FR-002 | `graphql.md`, `guide-quality-checklist.md` | PASS | Topic tiers + exercises + pitfalls included |
| FR-003 | `whiteboard-app-plan.md` | PASS | Actors and flows defined |
| FR-004 | `whiteboard-mvp-scope.md` | PASS | Explicit out-of-scope list included |
| FR-005 | `whiteboard-data-flows.md` | PASS | Event lifecycle sequence included |
| FR-006 | `whiteboard-milestones.md` | PASS | Four milestones with demo checks |
| FR-007 | `whiteboard-architecture.md` | PASS | Subscription + session + LWW choices documented |
| FR-008 | `conflict-acceptance.md` | PASS | Deterministic same-element ordering scenario included |
| FR-009 | `milestone-topic-map.md`, `milestone-outcomes.md` | PASS | Per-milestone learning outcomes and prompts included |
