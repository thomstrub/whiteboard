# Whiteboard MVP Milestones

## Milestone 1 — Foundation and Contract Setup
### Scope
- Establish service layout and GraphQL contract understanding.
- Confirm session, board, and element entities.
### Completion Criteria
- Contract `contracts/whiteboard.graphql` is reviewed and mapped to resolver responsibilities.
- Core terminology is aligned with `domain-glossary.md`.
### Demo Checks
- Walk through query/mutation/subscription fields and expected responsibilities.

## Milestone 2 — Core Mutation and Query Flow
### Scope
- Implement/plan session creation, board creation, and element upsert/delete flow.
- Persist board and element state.
### Completion Criteria
- End-to-end mutation-to-query flow is documented with deterministic state expectations.
- Failure behavior (invalid session or board) is documented.
### Demo Checks
- Simulated sequence: create session -> create board -> upsert -> query elements.

## Milestone 3 — Real-Time Event Streaming
### Scope
- Add/plan ordered subscription delivery for board events.
- Verify two-participant synchronization behavior.
### Completion Criteria
- Ordered revision behavior is explicitly defined.
- Recovery path via `boardEvents(afterRevision)` is documented.
### Demo Checks
- Two simulated subscribers receive identical ordered event sequence.

## Milestone 4 — Conflict Handling and Validation
### Scope
- Apply deterministic LWW behavior for concurrent same-element updates.
- Define validation artifacts for unit/integration/contract scenarios.
### Completion Criteria
- Conflict winner logic and tie-breaker behavior are documented.
- Test scenario artifacts exist for contract, integration, and unit perspectives.
### Demo Checks
- Run conflict scenario and verify expected winner from deterministic ordering rule.

## Learning Links
- Topic matrix: [Milestone Topic Map](./milestone-topic-map.md)
- Go references: [Milestone Go Topics](./milestone-go-topics.md)
- GraphQL references: [Milestone GraphQL Topics](./milestone-graphql-topics.md)
- Outcomes: [Milestone Outcomes](./milestone-outcomes.md)
