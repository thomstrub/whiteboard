# Whiteboard Domain Glossary

## Core Product Terms
- **Board**: A collaborative canvas container with participants and elements.
- **Participant Session**: A temporary guest identity (`sessionId` + display name) used for all write operations.
- **Whiteboard Element**: A drawable unit (`stroke`, `shape`, `text`) with payload metadata.
- **Whiteboard Event**: Ordered change record emitted for create/update/delete and collaboration signals.

## GraphQL/API Terms
- **Query**: Read operation (`board`, `boardElements`, `boardEvents`).
- **Mutation**: Write operation (`createGuestSession`, `createBoard`, `upsertElement`, `deleteElement`).
- **Subscription**: Real-time stream (`boardEventStream`) over WebSocket.
- **Contract**: Schema and behavior definition in `contracts/whiteboard.graphql`.

## Conflict and Ordering Terms
- **LWW (Last-Write-Wins)**: Concurrent updates resolve to the newest server timestamp.
- **Server Timestamp**: Time assigned by backend; authoritative for deterministic ordering.
- **Revision**: Monotonic board-level integer used to preserve event stream sequence.
- **Conflict Winner**: Event selected by deterministic ordering policy.

## Learning/Execution Terms
- **Milestone**: Time-boxed implementation phase with explicit completion checks.
- **Acceptance Check**: Concrete evidence that milestone requirements are complete.
- **Out of Scope**: Explicitly deferred capabilities (auth lifecycle, CRDT/OT, production HA).
