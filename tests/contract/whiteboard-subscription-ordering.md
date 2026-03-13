# Contract Test Cases: Subscription Ordering

## Objective
Verify `boardEventStream(boardId, sessionId)` delivers deterministic ordered events.

## Cases
1. **Monotonic revision delivery**
   - Given three sequential mutations on one board,
   - Expect subscriber receives revisions `r`, `r+1`, `r+2` in order.

2. **Concurrent same-element updates**
   - Given two writes for same element within overlap window,
   - Expect exactly one final winner according to LWW timestamp policy.

3. **Replay alignment**
   - Given client reconnects with `afterRevision = r`,
   - Expect replay starts at `r+1` and preserves order.

4. **Session requirement enforcement**
   - Given invalid `sessionId`,
   - Expect subscription is rejected with contract-level error.
