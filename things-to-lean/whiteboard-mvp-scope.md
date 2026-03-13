# Whiteboard MVP Scope

## In Scope
- Guest session creation and usage for all write operations.
- Board creation and board-level element listing.
- Element create/update/delete mutation flow.
- Ordered event stream subscriptions over WebSocket.
- Deterministic same-element conflict resolution using LWW by server timestamp.
- Test design artifacts for contract, integration, and unit conflict behavior.

## Explicitly Out of Scope
- User accounts, login, OAuth, and role-based authorization.
- CRDT/OT merge algorithms and advanced collaborative editing semantics.
- Production-grade observability, autoscaling, and multi-region failover.
- Multi-tenant billing, quota enforcement, or board sharing permissions.
- Rich whiteboard UX concerns (frontend rendering, offline-first sync).
