# Whiteboard Data Objects and Event Lifecycle

## Core Data Objects
- **ParticipantSession**: `{sessionId, displayName, joinedAt, lastSeenAt, activeBoardId}`
- **Board**: `{id, name, createdAt, updatedAt, createdBySessionId}`
- **WhiteboardElement**: `{id, boardId, type, payload, createdBySessionId, updatedBySessionId, createdAt, updatedAt, deletedAt}`
- **WhiteboardEvent**: `{id, boardId, elementId, eventType, eventPayload, originSessionId, serverTimestamp, revision}`

## Event Lifecycle Summary
1. **Input received**: mutation request arrives with `sessionId`.
2. **Validation**: confirm session, board, and payload compatibility.
3. **Persistence**: write element state and append event.
4. **Conflict handling**: if same-element race detected, apply LWW winner.
5. **Ordering assignment**: assign monotonic board `revision`.
6. **Broadcast**: publish ordered `WhiteboardEvent` to active subscribers.
7. **Read back**: clients can query `boardEvents(afterRevision)` for recovery.

## Determinism Rule
- Winner is the write with highest server timestamp.
- If timestamps tie, pick lexicographically higher event ID to keep ordering deterministic.
