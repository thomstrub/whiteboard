# Architecture Decisions Summary

## Decision Log

1. **Go 1.22+ service**
   - Why: Matches learning goals for idiomatic backend structure and concurrency.

2. **GraphQL API with schema-first contract**
   - Why: Preserves type-safe resolver learning and clear query/mutation/subscription separation.

3. **Relational persistence for board state and events**
   - Why: Supports durable state and deterministic ordering validation.

4. **WebSocket-based subscriptions in MVP**
   - Why: Real-time collaboration is a core learning objective.

5. **Guest session identity model**
   - Why: Keeps MVP simple while retaining attribution and collaboration context.

6. **Deterministic LWW conflict policy by server timestamp**
   - Why: Provides predictable outcomes for concurrent updates.

7. **Behavior-oriented test split (unit, integration, contract)**
   - Why: Enables fast feedback with coverage across domain rules and event delivery.
