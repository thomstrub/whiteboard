# Feature Specification: Go GraphQL Learning Foundation

**Feature Branch**: `001-go-graphql-learning`  
**Created**: 2026-03-13  
**Status**: Draft  
**Input**: User description: "As a developer, I would like to build a backend service that uses Go for the language and GraphQL as the database so that I can learn key takeaways for using Go and interacting with GraphQL. I first want a comprehensive list of important things to learn in a directory called things-to-lean with markdown files for both Go and Graph QL. Separately I want to plan a simple backend app that is a good use case for using Go and GraphQL and helps me learn the process along the way."

## Clarifications

### Session 2026-03-13

- Q: What should GraphQL represent in the planned backend architecture? → A: GraphQL API in Go backed by a relational database.
- Q: Which app use case should the learning project plan target? → A: Real-time collaborative whiteboard application.
- Q: How should real-time sync be handled in MVP? → A: Use GraphQL subscriptions/WebSocket in MVP from day one.
- Q: What identity model should MVP use for collaboration? → A: Guest users with display name and session ID.
- Q: How should concurrent edit conflicts be resolved in MVP? → A: Last-write-wins per element using server timestamp ordering.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Create learning guides (Priority: P1)

As a developer learning backend development, I want dedicated learning guides for Go and GraphQL so I can study the most important concepts before building an app.

**Why this priority**: The learning guides are the foundation for all later planning and implementation decisions.

**Independent Test**: Can be fully tested by reviewing the `things-to-lean` directory and confirming both topic guides exist, are readable, and contain complete topic lists.

**Acceptance Scenarios**:

1. **Given** a fresh workspace, **When** I inspect the project content, **Then** a `things-to-lean` directory exists.
2. **Given** the `things-to-lean` directory, **When** I open its files, **Then** I find one Markdown guide focused on Go and one Markdown guide focused on GraphQL.
3. **Given** each learning guide, **When** I review its contents, **Then** it includes a structured list of beginner-to-intermediate topics, practical exercises, and common pitfalls.

---

### User Story 2 - Plan a practice backend app (Priority: P2)

As a developer, I want a backend app plan tailored for learning so I can practice an end-to-end workflow with clear milestones.

**Why this priority**: A concrete app plan converts abstract learning topics into a practical learning path.

**Independent Test**: Can be tested by checking that a planning artifact defines app goal, target users, core flows, scoped feature set, and phased milestones.

**Acceptance Scenarios**:

1. **Given** the planning artifact, **When** I review it, **Then** it describes a real-time collaborative whiteboard use case scoped for learning.
2. **Given** the planning artifact, **When** I examine scope, **Then** it explicitly separates MVP functionality from out-of-scope enhancements.
3. **Given** the planning artifact, **When** I follow the milestones, **Then** I can progress from setup to a working MVP in ordered learning steps.

---

### User Story 3 - Connect learning topics to execution steps (Priority: P3)

As a developer, I want direct mapping between learning topics and implementation phases so I can understand why each concept matters while building.

**Why this priority**: Concept-to-practice mapping improves retention and reduces time spent learning topics with unclear relevance.

**Independent Test**: Can be tested by confirming each app milestone references specific learning topics and expected learning outcomes.

**Acceptance Scenarios**:

1. **Given** the learning guides and app plan, **When** I review each milestone, **Then** the plan identifies which Go and GraphQL concepts should be learned first for that milestone.
2. **Given** the concept mapping, **When** I complete a milestone, **Then** I can verify at least one concrete takeaway tied to that milestone.

### Edge Cases

- What happens if one learning guide is present but the other is missing?
- How does the plan handle topics that are too advanced for a beginner-focused MVP?
- What happens when planned milestones exceed a reasonable beginner project scope?
- How is consistency maintained if topic naming differs between the two guides?
- How are conflicting updates to the same whiteboard element resolved when two participants edit simultaneously?

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The project MUST include a top-level directory named `things-to-lean`.
- **FR-002**: The `things-to-lean` directory MUST contain a Markdown file dedicated to Go learning topics.
- **FR-003**: The `things-to-lean` directory MUST contain a Markdown file dedicated to GraphQL learning topics.
- **FR-004**: Each learning file MUST organize content into clearly labeled sections for fundamentals, data modeling, query/mutation behavior, error handling, testing, and debugging concepts relevant to the topic.
- **FR-005**: Each learning file MUST include a prioritized list of concepts from foundational to advanced-in-scope for a beginner backend project.
- **FR-006**: Each learning file MUST include practical exercises that can be completed independently of full app implementation.
- **FR-007**: The project MUST include a backend app planning document that defines a real-time collaborative whiteboard use case suitable for learning.
- **FR-008**: The app planning document MUST define actors, primary user flows, and core data involved in the planned app.
- **FR-009**: The app planning document MUST define MVP scope and explicitly list out-of-scope items.
- **FR-010**: The app planning document MUST provide a phased milestone sequence that a learner can execute in order.
- **FR-011**: The plan MUST map each milestone to specific learning topics from the Go and GraphQL guides.
- **FR-012**: The plan MUST include clear completion criteria for each milestone so progress can be self-assessed.
- **FR-013**: The planned backend architecture MUST treat GraphQL as the API/query layer implemented in Go, with persistent data stored in a relational database.
- **FR-014**: The real-time whiteboard plan MUST define an MVP boundary that limits complexity for a single learner while preserving core collaborative behavior.
- **FR-015**: The MVP plan MUST include live synchronization using GraphQL subscriptions over WebSocket from the first milestone that introduces multi-user collaboration.
- **FR-016**: The plan MUST define how drawing and text changes are broadcast and consumed with event propagation latency p95 <= 800ms in local development tests for 2-20 connected participants.
- **FR-017**: The MVP plan MUST use guest-based collaboration identity with a user-provided display name and server-issued session ID.
- **FR-018**: The MVP plan MUST exclude account registration and login while still associating whiteboard events with the originating guest session.
- **FR-019**: The MVP plan MUST define conflict resolution for concurrent updates to the same whiteboard element using last-write-wins based on server timestamp ordering.
- **FR-020**: The MVP plan MUST include acceptance criteria to verify deterministic ordering behavior for conflicting updates.

### Key Entities *(include if feature involves data)*

- **Learning Topic**: A concept to be learned, including title, priority level, rationale, and practice activity.
- **Learning Guide**: A structured collection of learning topics for one domain (Go or GraphQL), including progression order and pitfalls.
- **App Plan**: A scoped blueprint of the practice backend app, including use case, actors, flows, milestones, and completion criteria.
- **Milestone**: A bounded phase in the app plan with linked learning topics and measurable completion outcomes.
- **Whiteboard Event**: A real-time change message representing draw, text, move, or delete actions synchronized across participants.
- **Participant Session**: A temporary collaboration identity containing display name and session ID used to attribute whiteboard events.
- **Element Conflict**: Concurrent edits targeting the same whiteboard element, resolved by server timestamp with last-write-wins semantics.

## Assumptions

- The user is creating this as an individual learning project rather than for production deployment.
- The app use case should prioritize learning clarity over feature breadth.
- The initial plan should be understandable without external documentation.
- The requested directory name remains `things-to-lean` exactly as provided.
- For this learning plan, GraphQL is an API layer and not the persistence engine.
- The whiteboard MVP focuses on small-group collaboration for learning rather than production-scale usage.
- User identity scope is limited to guest sessions for MVP; full authentication is deferred.

## Dependencies

- Availability of the project repository structure where learning and planning documents can be added.
- A consistent Markdown documentation format across all created learning and planning files.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of required learning artifacts exist: one Go guide and one GraphQL guide inside `things-to-lean`.
- **SC-002**: Each learning guide includes at least 12 clearly categorized topics with at least 3 practical exercises.
- **SC-003**: The app planning document defines at least 4 ordered milestones, each with explicit completion criteria.
- **SC-004**: 100% of milestones include mapped Go and GraphQL learning topics.
- **SC-005**: A new learner can read the plan and identify MVP scope and first implementation step in under 10 minutes.
