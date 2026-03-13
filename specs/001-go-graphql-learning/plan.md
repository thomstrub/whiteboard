# Implementation Plan: Go GraphQL Learning Foundation

**Branch**: `001-go-graphql-learning` | **Date**: 2026-03-13 | **Spec**: `/specs/001-go-graphql-learning/spec.md`
**Input**: Feature specification from `/specs/001-go-graphql-learning/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/plan-template.md` for the execution workflow.

## Summary

Create a learning-first backend foundation centered on two outcomes: (1) structured learning guides in `things-to-lean` for Go and GraphQL, and (2) a scoped implementation plan for a real-time collaborative whiteboard API. The technical approach uses Go for service logic, GraphQL (query/mutation/subscription) as the API layer, relational persistence for board state, guest session identity, and last-write-wins conflict handling by server timestamp.

## Technical Context

**Language/Version**: Go 1.22+  
**Primary Dependencies**: GraphQL server library for Go (gqlgen), WebSocket transport support, Go SQL driver + migration tooling, standard testing (`testing`)  
**Storage**: Relational database (PostgreSQL preferred; SQLite acceptable for local learning mode)  
**Testing**: Go unit tests, GraphQL resolver tests, subscription integration tests, repository integration tests  
**Target Platform**: Linux/macOS local development; container-ready backend service
**Project Type**: Backend web service (GraphQL API)
**Performance Goals**: Broadcast whiteboard events to connected participants with event propagation latency p95 <= 800ms in local learning environment (2-20 participants)
**Constraints**: MVP scope only; guest identity only; deterministic last-write-wins ordering by server timestamp; no production-grade auth in MVP
**Scale/Scope**: Small-group collaboration (2-20 concurrent participants per board), single-service deployment, one primary board domain

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

Constitution loaded from `.specify/memory/constitution.md`.

Pre-Phase-0 Gate Result: **PASS**
- Plan remains traceable to approved specification scope.
- Story independence and incremental checkpoints are preserved.
- Measurable quality thresholds are defined for performance and conflict behavior.

Post-Phase-1 Gate Result: **PASS**
- Design artifacts keep MVP boundaries explicit.
- Contracts and data model align with clarified decisions (GraphQL API layer, relational persistence, guest sessions, LWW conflict handling).
- No scope expansion beyond whiteboard learning use case.

## Project Structure

### Documentation (this feature)

```text
specs/001-go-graphql-learning/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── whiteboard.graphql
└── tasks.md
```

### Source Code (repository root)

```text
cmd/
└── server/
    └── main.go

internal/
├── graphql/
│   ├── schema/
│   ├── resolvers/
│   └── subscriptions/
├── whiteboard/
│   ├── model/
│   ├── service/
│   └── conflict/
├── session/
│   ├── model/
│   └── service/
└── persistence/
    ├── migrations/
    ├── repository/
    └── db/

things-to-lean/
├── go.md
└── graphql.md

tests/
├── unit/
├── integration/
└── contract/
```

**Structure Decision**: Single backend service with internal domain modules and a dedicated `things-to-lean` documentation directory. This structure minimizes complexity while preserving clear boundaries for schema contracts, domain logic, persistence, and tests.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

No constitution violations currently tracked.
