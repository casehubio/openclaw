# io.casehub.openclaw.context.ContextMessage

**Package:** `io.casehub.openclaw.context`

**Kind:** `record`

One message entry in a ChannelContextWindow ring buffer.

`windowSeq` is a global monotonic counter assigned by
`ChannelContextWindowService` — not Qhorus's per-channel sequenceNumber.

`receivedAt` is stamped at ingestion time (`Instant.now()`) inside
`ChannelContextWindowService.add` — not taken from Qhorus (MessageReceivedEvent
carries no timestamp). Used only for TTL eviction; `windowSeq` governs ordering.

`correlationId` is nullable: COMMAND and QUERY originate correlations; other
types carry the correlation they were issued with; EVENT has none.

## Fields

### `channelId` (`java.util.UUID`)

### `channelName` (`java.lang.String`)

### `content` (`java.lang.String`)

### `correlationId` (`java.lang.String`)

### `messageType` (`MessageType`)

### `receivedAt` (`java.time.Instant`)

### `senderId` (`java.lang.String`)

### `windowSeq` (`long`)

## Record Components

### `channelId` (`java.util.UUID`)

### `channelName` (`java.lang.String`)

### `content` (`java.lang.String`)

### `correlationId` (`java.lang.String`)

### `messageType` (`MessageType`)

### `receivedAt` (`java.time.Instant`)

### `senderId` (`java.lang.String`)

### `windowSeq` (`long`)

## Constructors

### `public ContextMessage(long windowSeq, java.util.UUID channelId, java.lang.String channelName, MessageType messageType, java.lang.String senderId, java.lang.String correlationId, java.lang.String content, java.time.Instant receivedAt)`

#### Parameters

- `windowSeq` (`long`)
- `channelId` (`java.util.UUID`)
- `channelName` (`java.lang.String`)
- `messageType` (`MessageType`)
- `senderId` (`java.lang.String`)
- `correlationId` (`java.lang.String`)
- `content` (`java.lang.String`)
- `receivedAt` (`java.time.Instant`)

## Methods

### `public java.util.UUID channelId()`

### `public java.lang.String channelName()`

### `public java.lang.String content()`

### `public java.lang.String correlationId()`

### `public final boolean equals(java.lang.Object o)`

#### Parameters

- `o` (`java.lang.Object`)

### `public final int hashCode()`

### `public MessageType messageType()`

### `public java.time.Instant receivedAt()`

### `public java.lang.String senderId()`

### `public final java.lang.String toString()`

### `public long windowSeq()`
