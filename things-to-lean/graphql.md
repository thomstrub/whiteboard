# GraphQL Learning Guide for Whiteboard Backend

## Learning Objective
Design and operate a schema-first GraphQL API with real-time subscriptions for collaborative editing.

## Topic Outline

### Foundational
1. **Schema-first design** — define contract before resolver implementation.
2. **Type system essentials** — model board, session, element, and event types.
3. **Queries vs mutations** — separate read paths from write paths.
4. **Input validation boundaries** — validate required fields and enum constraints.

### Core
5. **Resolver structure and dependency injection** — connect domain services cleanly.
6. **Mutation workflow** — session validation, persistence, event emission.
7. **Subscription transport over WebSocket** — real-time stream lifecycle.
8. **Ordered event stream semantics** — enforce monotonic `revision` delivery.
9. **Custom scalars (`Time`, `JSON`)** — define encoding and validation expectations.
10. **Contract-driven development** — keep implementation aligned with `whiteboard.graphql`.

### Advanced-in-scope
11. **Subscription authorization-by-session in MVP** — enforce guest-session operation context.
12. **Conflict visibility via event types** — represent deterministic resolution outcomes.
13. **Schema evolution strategy** — additive changes and deprecation discipline.
14. **Contract testing approach** — validate operation shape and ordering expectations.

## Practical Exercises
1. Add resolver tests for `upsertElement` validating session requirement and event emission.
2. Simulate two clients on `boardEventStream` and confirm they receive the same ordered revisions.
3. Write a contract checklist for mutation failure cases (invalid session, invalid board, stale update).

## Common Pitfalls
- Treating GraphQL as the data store instead of an API contract.
- Returning unordered subscription events.
- Overloading a single mutation with unrelated side effects.
- Allowing schema drift between contract docs and resolver behavior.
