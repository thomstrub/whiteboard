# Go Learning Guide for Whiteboard Backend

## Learning Objective
Build enough Go proficiency to implement and validate a real-time GraphQL backend MVP.

## Topic Outline

### Foundational
1. **Project layout and packages** — organize `cmd`, `internal`, and domain modules.
2. **Structs, methods, and interfaces** — model board/session/element behavior.
3. **Error handling patterns** — return wrapped errors with context.
4. **Context propagation** — handle cancellation/timeouts in request and subscription paths.

### Core
5. **Goroutines and channels** — broadcast board events to multiple subscribers.
6. **Mutex/RWMutex basics** — protect shared in-memory state in learning mode.
7. **JSON encoding/decoding** — manage flexible element payloads safely.
8. **Time handling** — assign authoritative server timestamps for LWW.
9. **Database access with `database/sql`** — persist boards/elements/events and query by board.
10. **Migrations and schema evolution** — keep local and test DB structure reproducible.

### Advanced-in-scope
11. **Deterministic conflict resolution services** — compare concurrent updates by server time.
12. **Repository and service boundaries** — isolate persistence from business rules.
13. **Subscription fan-out backpressure basics** — avoid blocked publishers from slow clients.
14. **Testing seams and table-driven tests** — validate conflict and ordering behavior.

## Practical Exercises
1. Implement a `ResolveConflict(existing, incoming)` function and table-driven tests for timestamp ties.
2. Build an in-memory event broadcaster using channels and validate ordered delivery to two listeners.
3. Add repository integration tests that insert events and verify monotonic revision order.

## Common Pitfalls
- Using client-provided timestamps for conflict resolution.
- Sharing mutable maps across goroutines without synchronization.
- Mixing transport concerns directly into domain services.
- Ignoring `context.Context` cancellation in long-lived subscription handlers.
