# Integration Scenario: Concurrent Same-Element Updates

## Goal
Validate end-to-end deterministic conflict resolution and ordered broadcast.

## Scenario
1. Create two guest sessions (`S1`, `S2`) and one board.
2. Create element `E1`.
3. Send overlapping `upsertElement` updates from both sessions for `E1`.
4. Capture persisted element payload and emitted event stream.

## Expected Results
- Persisted winner matches highest server timestamp event.
- Tie case uses deterministic eventId lexical fallback.
- Event stream revisions remain strictly increasing.
- Both subscribers observe identical winner payload.
