# Quickstart — Go + GraphQL Learning Feature

## Goal
Deliver two learning guides and a starter implementation path for a real-time collaborative whiteboard backend using Go + GraphQL.

## Prerequisites
- Go 1.22+
- Docker (optional for local PostgreSQL)
- GraphQL playground client (browser or IDE plugin)

## Deliverable Checklist
1. `things-to-lean/go.md` exists with prioritized Go topics and exercises.
2. `things-to-lean/graphql.md` exists with prioritized GraphQL topics and exercises.
3. Whiteboard MVP planning artifacts exist:
   - `things-to-lean/whiteboard-app-plan.md`
   - `things-to-lean/whiteboard-mvp-scope.md`
   - `things-to-lean/whiteboard-data-flows.md`
   - `things-to-lean/whiteboard-milestones.md`
   - `things-to-lean/whiteboard-architecture.md`
   - `things-to-lean/conflict-acceptance.md`
4. Learning-to-execution mapping artifacts exist:
   - `things-to-lean/milestone-topic-map.md`
   - `things-to-lean/milestone-go-topics.md`
   - `things-to-lean/milestone-graphql-topics.md`
   - `things-to-lean/milestone-outcomes.md`
5. Validation artifacts exist:
   - `tests/contract/whiteboard-subscription-ordering.md`
   - `tests/integration/whiteboard-conflict-ordering.md`
   - `tests/unit/lww-conflict-resolution.md`

## Milestone Path (Learning-Oriented)

### Milestone 1 — Foundations and Setup
- Initialize Go service skeleton and project structure.
- Load and review Go/GraphQL learning guides.
- Define baseline GraphQL schema and resolver stubs.
- Completion check: service starts and schema introspection works.

### Milestone 2 — Core Whiteboard CRUD
- Implement guest session creation.
- Implement board creation and element upsert/delete mutations.
- Persist boards/elements in relational storage.
- Completion check: query + mutation flows verified in GraphQL client.

### Milestone 3 — Real-Time Collaboration
- Implement subscription transport over WebSocket.
- Publish whiteboard events for create/update/delete actions.
- Ensure deterministic ordering by board revision.
- Completion check: two clients receive near real-time updates.

### Milestone 4 — Conflict Handling + Hardening
- Apply last-write-wins by server timestamp for same-element concurrent updates.
- Add tests for deterministic conflict outcomes.
- Document known limits and out-of-scope production concerns.
- Completion check: conflict test scenario consistently resolves to expected winner.

## Suggested Validation Commands (to implement in later tasks)
- `go test ./...`
- Run contract checks against `contracts/whiteboard.graphql`
- Integration scenario: two concurrent clients update same element
- Manual doc read-through: complete `things-to-lean/README.md` navigation path in under 10 minutes

## Out of Scope (MVP)
- Full user authentication and account lifecycle
- CRDT/OT advanced merge strategies
- Multi-region/high-availability production scaling

## Navigation
- Learning index: `things-to-lean/README.md`
- Planning index: `things-to-lean/planning-index.md`
- Traceability matrix: `things-to-lean/requirement-traceability.md`
