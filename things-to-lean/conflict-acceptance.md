# Conflict Acceptance Criteria

## Deterministic Same-Element Update Criteria
1. Given two valid concurrent updates targeting the same `elementId`, the backend resolves exactly one winner.
2. Winner is selected by higher server timestamp (`LWW_SERVER_TIMESTAMP`).
3. If timestamps are equal, deterministic tie-breaker selects the event with higher lexical `eventId`.
4. All subscribers observe the same winner and final element payload.
5. Event revision ordering remains strictly monotonic after conflict resolution.

## Deterministic Ordering Validation Scenario

### Input
- Board `B1`, element `E1`.
- Event `A`: payload `{x: 100, y: 120}`, server timestamp `2026-03-13T12:00:01.100Z`, eventId `evt-100`.
- Event `B`: payload `{x: 140, y: 160}`, server timestamp `2026-03-13T12:00:01.150Z`, eventId `evt-099`.

### Expected Winner Logic
- `B` wins because `12:00:01.150Z > 12:00:01.100Z`.
- Final persisted element payload is `{x: 140, y: 160}`.
- Subscription stream contains conflict result in deterministic revision order.

### Tie Example
- If timestamps are both `2026-03-13T12:00:02.000Z`, `evt-200` beats `evt-150` by lexical eventId tie-breaker.
