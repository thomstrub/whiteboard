# Whiteboard App Plan: Use Case and Actors

## Primary Use Case
Small groups collaborate on a shared whiteboard in near real time through a GraphQL API. Participants create a board, add or update elements, and observe updates from other participants as ordered events.

## Actors
- **Guest Participant**: Joins with display name and edits board elements.
- **Board Creator**: Guest who creates initial board and seeds first elements.
- **Backend Service**: Validates operations, persists state, resolves conflicts, emits ordered events.

## Core Flows
1. Guest creates a session and receives `sessionId`.
2. Guest creates or opens a board.
3. Guest issues `upsertElement`/`deleteElement` mutations.
4. Service persists change, computes conflict winner if needed, increments revision.
5. Service pushes event to all subscribers on `boardEventStream`.

## Key Success Signals
- Writes require a valid guest session.
- Two participants see the same event order.
- Same-element concurrent updates resolve deterministically.
