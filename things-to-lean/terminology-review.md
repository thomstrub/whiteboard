# Terminology Consistency Review

## Findings

| Term | Canonical Usage | Checked Artifacts | Result |
|---|---|---|---|
| Guest Session | `ParticipantSession` with `sessionId` | app plan, architecture, contract docs | Consistent |
| Whiteboard Event | Ordered change record with `revision` | data flows, architecture, conflict acceptance | Consistent |
| LWW | Last-write-wins by server timestamp | architecture, conflict acceptance, milestones | Consistent |
| Subscription | `boardEventStream` real-time channel | architecture, graphql guide, quickstart | Consistent |
| Out of Scope | deferred non-MVP capabilities | mvp scope, quickstart, milestones | Consistent |

## Actions
- No blocking terminology conflicts found.
- Maintain glossary-first updates when adding new artifacts.
