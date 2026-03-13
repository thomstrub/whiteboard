# Unit Test Design: LWW Conflict Resolution

## Function Under Test
`ResolveConflict(existingEvent, incomingEvent) -> winnerEvent`

## Test Matrix
1. Incoming timestamp newer -> incoming wins.
2. Existing timestamp newer -> existing wins.
3. Equal timestamps + incoming eventId higher lexical -> incoming wins.
4. Equal timestamps + existing eventId higher lexical -> existing wins.
5. Null/invalid timestamp input -> validation error.

## Assertions
- Winner selection is deterministic and stable across repeated runs.
- No reliance on client-provided timestamps.
- Comparator is pure and side-effect free.
