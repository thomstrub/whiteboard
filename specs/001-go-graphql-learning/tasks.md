# Tasks: Go GraphQL Learning Foundation

**Input**: Design documents from `/specs/001-go-graphql-learning/`
**Prerequisites**: plan.md (required), spec.md (required), research.md, data-model.md, contracts/, quickstart.md

**Tests**: Test tasks are included to align with the implementation plan quality gates (unit, integration, and contract coverage).

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Establish repository structure and base documentation locations used by all stories.

- [X] T001 Create documentation directories `things-to-lean/` and `things-to-lean/templates/` at repository root
- [X] T002 Create learning index file in `things-to-lean/README.md`
- [X] T003 Create app planning index file in `things-to-lean/planning-index.md`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Create shared planning foundations that all user stories depend on.

**⚠️ CRITICAL**: No user story work should begin until this phase is complete.

- [X] T004 Normalize whiteboard domain glossary in `things-to-lean/domain-glossary.md`
- [X] T005 Align functional-requirement traceability matrix in `things-to-lean/requirement-traceability.md`
- [X] T006 [P] Record architecture decisions summary in `things-to-lean/architecture-decisions.md`
- [X] T007 [P] Create milestone acceptance checklist template in `things-to-lean/templates/milestone-checklist.md`
- [X] T008 Link foundational references from `things-to-lean/README.md`

**Checkpoint**: Foundation ready; user stories can proceed independently.

---

## Phase 3: User Story 1 - Create learning guides (Priority: P1) 🎯 MVP

**Goal**: Deliver complete Go and GraphQL learning guides in the required directory.

**Independent Test**: Open `things-to-lean/go.md` and `things-to-lean/graphql.md` and verify each has foundational-to-advanced-in-scope topics, practical exercises, and common pitfalls.

### Implementation for User Story 1

- [X] T009 [US1] Create Go learning guide outline in `things-to-lean/go.md`
- [X] T010 [US1] Create GraphQL learning guide outline in `things-to-lean/graphql.md`
- [X] T011 [P] [US1] Add Go fundamentals, concurrency, and backend patterns topics in `things-to-lean/go.md`
- [X] T012 [P] [US1] Add GraphQL schema, resolver, mutation, and subscription topics in `things-to-lean/graphql.md`
- [X] T013 [P] [US1] Add at least 3 Go practical exercises and pitfalls in `things-to-lean/go.md`
- [X] T014 [P] [US1] Add at least 3 GraphQL practical exercises and pitfalls in `things-to-lean/graphql.md`
- [X] T015 [US1] Add guide completion checklist with topic/exercise counts in `things-to-lean/guide-quality-checklist.md`
- [X] T016 [US1] Update `things-to-lean/README.md` with navigation and learning order for both guides

**Checkpoint**: User Story 1 is independently complete and testable.

---

## Phase 4: User Story 2 - Plan a practice backend app (Priority: P2)

**Goal**: Produce a complete learning-oriented plan for a real-time collaborative whiteboard backend MVP.

**Independent Test**: Review planning docs and confirm use case, actors, core flows, MVP scope, out-of-scope list, and phased milestones with completion criteria.

### Implementation for User Story 2

- [X] T017 [US2] Create whiteboard use-case and actor definition in `things-to-lean/whiteboard-app-plan.md`
- [X] T018 [P] [US2] Define MVP scope and explicit out-of-scope features in `things-to-lean/whiteboard-mvp-scope.md`
- [X] T019 [P] [US2] Define core data objects and event lifecycle summary in `things-to-lean/whiteboard-data-flows.md`
- [X] T020 [US2] Create phased milestone plan (minimum 4 milestones) in `things-to-lean/whiteboard-milestones.md`
- [X] T021 [US2] Add milestone completion criteria and demo checks in `things-to-lean/whiteboard-milestones.md`
- [X] T022 [US2] Document MVP real-time architecture choices (subscriptions, guest sessions, LWW) in `things-to-lean/whiteboard-architecture.md`
- [X] T023 [US2] Update `things-to-lean/planning-index.md` with links to all planning artifacts
- [X] T024 [US2] Define deterministic conflict acceptance criteria for same-element concurrent updates in `things-to-lean/conflict-acceptance.md`
- [X] T025 [US2] Document deterministic ordering validation scenario with expected winner logic in `things-to-lean/conflict-acceptance.md`

**Checkpoint**: User Story 2 is independently complete and testable.

---

## Phase 5: User Story 3 - Connect learning topics to execution steps (Priority: P3)

**Goal**: Map each implementation milestone to concrete Go and GraphQL learning objectives.

**Independent Test**: For every milestone, verify linked Go + GraphQL topics and at least one explicit learning takeaway.

### Implementation for User Story 3

- [X] T026 [US3] Create milestone-to-topic mapping matrix in `things-to-lean/milestone-topic-map.md`
- [X] T027 [P] [US3] Add per-milestone Go topic references in `things-to-lean/milestone-go-topics.md`
- [X] T028 [P] [US3] Add per-milestone GraphQL topic references in `things-to-lean/milestone-graphql-topics.md`
- [X] T029 [US3] Create milestone learning outcomes checklist in `things-to-lean/milestone-outcomes.md`
- [X] T030 [US3] Add self-assessment prompts per milestone in `things-to-lean/milestone-outcomes.md`
- [X] T031 [US3] Update `things-to-lean/whiteboard-milestones.md` with links to mapped topics and outcomes

**Checkpoint**: User Story 3 is independently complete and testable.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Improve consistency, traceability, and learner usability across all stories.

- [X] T032 [P] Record cross-document terminology consistency findings in `things-to-lean/terminology-review.md`
- [X] T033 [P] Add final requirement-to-artifact validation table in `things-to-lean/requirement-traceability.md`
- [X] T034 Validate quickstart alignment and update links in `specs/001-go-graphql-learning/quickstart.md`
- [X] T035 Final editorial pass for readability and sequencing in `things-to-lean/README.md`
- [X] T036 [P] Add GraphQL contract test cases for subscription ordering in `tests/contract/whiteboard-subscription-ordering.md`
- [X] T037 [P] Add integration test scenario for concurrent same-element updates in `tests/integration/whiteboard-conflict-ordering.md`
- [X] T038 [P] Add unit test case design for LWW conflict resolution in `tests/unit/lww-conflict-resolution.md`
- [X] T039 Add timed first-read usability validation (<10 minutes) and outcomes in `things-to-lean/usability-check.md`

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1 (Setup)**: No dependencies.
- **Phase 2 (Foundational)**: Depends on Phase 1 completion; blocks all user stories.
- **Phase 3 (US1)**: Depends on Phase 2 completion.
- **Phase 4 (US2)**: Depends on Phase 2 completion.
- **Phase 5 (US3)**: Depends on Phase 2 and on existence of US1 + US2 artifacts.
- **Phase 6 (Polish)**: Depends on all selected user stories being complete.

### User Story Dependencies

- **US1 (P1)**: Independent after Foundational phase.
- **US2 (P2)**: Independent after Foundational phase.
- **US3 (P3)**: Depends on outputs from US1 (learning guides) and US2 (milestone plan).

### Within Each User Story

- Create base artifact files first.
- Fill content sections next.
- Add validation/checklist content last.
- Confirm independent test criteria before moving on.

---

## Parallel Execution Examples

### User Story 1

- Run T011 and T012 in parallel (different guide files).
- Run T013 and T014 in parallel (different guide files).

### User Story 2

- Run T018 and T019 in parallel (different planning files).

### User Story 3

- Run T027 and T028 in parallel after T026 creates the matrix structure.

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1 and Phase 2.
2. Complete Phase 3 (US1).
3. Validate guide completeness and required counts.
4. Stop and review before expanding scope.

### Incremental Delivery

1. Deliver US1 learning guides.
2. Deliver US2 whiteboard app planning docs.
3. Deliver US3 milestone-topic mapping and outcomes.
4. Complete Polish phase for consistency and traceability.

### Parallel Team Strategy

1. One contributor completes Setup + Foundational.
2. Contributor A executes US1 while Contributor B executes US2.
3. Contributor C starts US3 once US1 and US2 artifacts exist.
4. Final cross-cutting polish done collaboratively.

---

## Notes

- All tasks follow strict checklist format: `- [ ] T### [P?] [US?] Description with file path`.
- `[P]` tasks are parallel-safe only when they target different files or non-overlapping edits.
- Story labels are included only for user story phases.
- This task list is immediately executable by an LLM without additional context.
