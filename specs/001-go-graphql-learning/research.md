# Phase 0 Research — Go GraphQL Learning Foundation

## Decision 1: Use Go 1.22+ with gqlgen-style GraphQL server architecture
- **Decision**: Implement the planned backend around Go 1.22+ and a codegen-oriented GraphQL server approach (gqlgen family) with resolvers per domain capability.
- **Rationale**: This aligns with the learning goal of understanding idiomatic Go structure, type safety in GraphQL resolvers, and maintainable schema-first development.
- **Alternatives considered**:
  - Hand-rolled GraphQL handlers: rejected due to higher maintenance overhead and weaker learning transfer for common Go GraphQL projects.
  - Non-codegen GraphQL libraries: rejected for lower compile-time guidance while learning.

## Decision 2: Treat GraphQL strictly as API layer, persist state in relational DB
- **Decision**: Use GraphQL for query/mutation/subscription interactions and relational storage for board/session/event persistence.
- **Rationale**: Matches clarified requirement FR-013 and avoids architectural confusion between query layer and persistence.
- **Alternatives considered**:
  - In-memory only persistence: rejected because it weakens learning of durable state and event ordering.
  - Document DB first: rejected to reduce schema/index complexity for a beginner-focused MVP.

## Decision 3: Real-time updates through GraphQL subscriptions over WebSocket in MVP
- **Decision**: Include subscriptions in MVP milestone where collaborative behavior begins.
- **Rationale**: Explicitly required by clarification and critical to demonstrate Go concurrency patterns in broadcast fan-out.
- **Alternatives considered**:
  - Polling-first then subscriptions: rejected by user preference during clarification.
  - Manual refresh only: rejected because it fails core collaborative value.

## Decision 4: Guest identity model with display name + server-issued session ID
- **Decision**: Support anonymous guest sessions and event attribution without account system.
- **Rationale**: Preserves collaboration realism while keeping MVP learning scope manageable.
- **Alternatives considered**:
  - Full auth in MVP: rejected as scope-expanding and distracts from core learning goals.
  - No identity at all: rejected because participant attribution and conflict visibility become unclear.

## Decision 5: Conflict handling with deterministic last-write-wins (LWW)
- **Decision**: Resolve concurrent edits per element by server timestamp ordering with LWW semantics.
- **Rationale**: Deterministic, testable, and simple enough for beginner implementation while still demonstrating concurrency tradeoffs.
- **Alternatives considered**:
  - CRDT/OT: rejected for complexity beyond MVP learning scope.
  - Pessimistic locking: rejected because it adds session/lock lifecycle complexity and weaker collaborative UX.

## Decision 6: Testing strategy focused on behavior seams
- **Decision**: Split tests into unit (domain rules), integration (repository + subscription flow), and contract (GraphQL schema operations).
- **Rationale**: Supports progressive learning, quick feedback loops, and direct mapping to milestones.
- **Alternatives considered**:
  - Integration-only tests: rejected due to slower feedback and poorer fault isolation.
  - Unit-only tests: rejected because subscription and transport behaviors need system-level validation.

## Decision 7: Scoped performance and scale targets for learning
- **Decision**: Target small-group boards (2-20 participants), local dev reliability, and event propagation latency p95 <= 800ms in local tests.
- **Rationale**: Keeps metrics meaningful without requiring production optimization work.
- **Alternatives considered**:
  - Production-grade throughput targets: rejected as out of scope for this feature.
  - No performance targets: rejected because measurable outcomes are required by plan quality gates.
