# Milestone-to-Topic Mapping Matrix

| Milestone | Implementation Focus | Go Topics | GraphQL Topics | Learning Takeaway |
|---|---|---|---|---|
| M1 Foundation | Service layout + contract grounding | Packages, interfaces, context | Schema-first design, type system | A clear contract and module boundaries reduce rework |
| M2 Core Flow | Session/board/element mutations and queries | Struct modeling, error handling, SQL basics | Query vs mutation, resolver workflow | Reliable write/read paths depend on explicit validation |
| M3 Real-Time | Event stream delivery to clients | Goroutines, channels, synchronization | Subscriptions, ordered delivery semantics | Concurrency primitives directly shape UX consistency |
| M4 Conflicts | Concurrent same-element update handling | Time semantics, deterministic services, tests | Event ordering guarantees, conflict visibility | Deterministic rules make collaboration debuggable |
