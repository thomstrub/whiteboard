# Data Model — Real-Time Collaborative Whiteboard (Learning MVP)

## 1. LearningGuide
Represents one documentation guide in `things-to-lean`.

### Fields
- `id` (string, stable slug: `go` or `graphql`)
- `title` (string, required)
- `topicCount` (integer, derived)
- `exerciseCount` (integer, derived)
- `path` (string, required, markdown file path)

### Validation
- `id` must be unique per guide.
- `topicCount >= 12` and `exerciseCount >= 3` for SC-002.

## 2. LearningTopic
Represents a concept entry inside a learning guide.

### Fields
- `id` (string)
- `guideId` (string, foreign key to `LearningGuide.id`)
- `title` (string, required)
- `priority` (enum: `foundational`, `core`, `advanced-in-scope`)
- `rationale` (string, required)
- `practiceActivity` (string, required)
- `pitfall` (string, optional)

### Validation
- `title` non-empty.
- `priority` required.
- `practiceActivity` required.

## 3. Board
Primary collaborative whiteboard container.

### Fields
- `id` (UUID)
- `name` (string, required)
- `createdAt` (timestamp)
- `updatedAt` (timestamp)
- `createdBySessionId` (string)

### Validation
- `name` length 1..120.

## 4. ParticipantSession
Temporary identity for collaboration.

### Fields
- `sessionId` (string, server-issued, unique)
- `displayName` (string, user-provided)
- `joinedAt` (timestamp)
- `lastSeenAt` (timestamp)
- `activeBoardId` (UUID, nullable)

### Validation
- `displayName` length 1..40.
- `sessionId` immutable once issued.

## 5. WhiteboardElement
Logical drawable unit (shape/text/stroke metadata).

### Fields
- `id` (UUID)
- `boardId` (UUID)
- `type` (enum: `stroke`, `shape`, `text`)
- `payload` (JSON, type-specific attributes)
- `createdBySessionId` (string)
- `updatedBySessionId` (string)
- `createdAt` (timestamp)
- `updatedAt` (timestamp)
- `deletedAt` (timestamp, nullable)

### Validation
- `payload` must match `type` schema.
- `deletedAt` null for active elements.

## 6. WhiteboardEvent
Event stream item used for subscription fan-out and auditing order.

### Fields
- `id` (UUID)
- `boardId` (UUID)
- `elementId` (UUID, nullable for board-level events)
- `eventType` (enum: `created`, `updated`, `deleted`, `cursor`, `textAdded`)
- `eventPayload` (JSON)
- `originSessionId` (string)
- `serverTimestamp` (timestamp, ordering key)
- `revision` (bigint, monotonically increasing per board)

### Validation
- `serverTimestamp` assigned by server only.
- `revision` strictly increasing per `boardId`.

## 7. ElementConflict
Derived record for concurrent write handling visibility (optional persisted table or structured log).

### Fields
- `boardId` (UUID)
- `elementId` (UUID)
- `losingEventId` (UUID)
- `winningEventId` (UUID)
- `resolutionPolicy` (string: `LWW_SERVER_TIMESTAMP`)
- `resolvedAt` (timestamp)

### Validation
- `winningEvent.serverTimestamp >= losingEvent.serverTimestamp`.

## Relationships
- `LearningGuide 1..* LearningTopic`
- `Board 1..* WhiteboardElement`
- `Board 1..* WhiteboardEvent`
- `ParticipantSession 1..* WhiteboardEvent` via `originSessionId`
- `WhiteboardElement 1..* WhiteboardEvent` for create/update/delete lifecycle

## State Transitions

### WhiteboardElement
- `absent -> active` on `created`
- `active -> active` on `updated`
- `active -> deleted` on `deleted`
- Conflict rule on concurrent `updated`: apply event with latest `serverTimestamp`

### ParticipantSession
- `new -> active` on join/session issue
- `active -> idle` on inactivity timeout
- `idle -> active` on reconnect/heartbeat
- `active|idle -> ended` on explicit leave or expiration
