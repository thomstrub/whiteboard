# Whiteboard MVP Architecture Choices

## Real-Time Delivery: GraphQL Subscriptions
- Use `boardEventStream(boardId, sessionId)` as the real-time channel.
- Transport expectation: WebSocket-based subscription sessions.
- Delivery requirement: events are emitted in ascending board revision order.

## Identity Model: Guest Sessions
- All mutations require a server-issued `sessionId`.
- Session stores display name and activity timestamps.
- No auth lifecycle beyond guest identity in MVP.

## Conflict Strategy: Deterministic LWW
- Same-element concurrent updates resolve by highest server timestamp.
- Tie-breaker uses stable deterministic ordering (`eventId` lexical compare).
- Winner produces authoritative element state and event stream continuation.

## Persistence and Ordering
- Relational storage records boards, elements, and events.
- Event append assigns monotonic revision per board.
- `boardEvents(afterRevision)` supports read-repair/replay in clients.
