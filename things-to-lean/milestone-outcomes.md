# Milestone Learning Outcomes

## Outcomes Checklist

### M1 Foundation
- [x] I can explain how schema-first design maps to resolver boundaries.
- [x] I can describe the role of each core whiteboard entity.

### M2 Core Flow
- [x] I can trace a mutation from request validation to persisted state.
- [x] I can explain how session requirements protect write operations.

### M3 Real-Time
- [x] I can describe how event revisions keep subscribers in sync.
- [x] I can explain why goroutine/channel design affects broadcast reliability.

### M4 Conflicts
- [x] I can explain deterministic LWW winner selection and tie-breaking.
- [x] I can design tests that prove same-element update determinism.

## Self-Assessment Prompts
- **M1**: Which schema type is most likely to drift from domain logic, and how will you catch it early?
- **M2**: What are the minimum validation checks before accepting `upsertElement`?
- **M3**: How do you prevent one slow subscriber from blocking all event delivery?
- **M4**: Which edge cases break deterministic ordering if tie-breakers are omitted?
