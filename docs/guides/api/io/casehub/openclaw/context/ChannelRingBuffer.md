# io.casehub.openclaw.context.ChannelRingBuffer

**Package:** `io.casehub.openclaw.context`

**Kind:** `class`

Per-channel bounded ring buffer of `ContextMessage` entries.
Package-private — accessed only by `ChannelContextWindowService`.

<p>All methods are synchronized on `this`. Contention is per-channel;
concurrent writes to different channels proceed without blocking each other.

## Fields

### `lastActivity` (`java.time.Instant`)

### `lastEvictionWindowSeq` (`long`)

### `maxSize` (`int`)

### `messages` (`java.util.Deque<io.casehub.openclaw.context.ContextMessage>`)

### `ttl` (`java.time.Duration`)

## Constructors

### `ChannelRingBuffer(int maxSize, java.time.Duration ttl)`

#### Parameters

- `maxSize` (`int`)
- `ttl` (`java.time.Duration`)

## Methods

### `synchronized void add(io.casehub.openclaw.context.ContextMessage message)`

#### Parameters

- `message` (`io.casehub.openclaw.context.ContextMessage`)

### `synchronized void evictExpired(java.time.Instant now)`

#### Parameters

- `now` (`java.time.Instant`)

### `synchronized java.time.Instant lastActivity()`

### `synchronized long lastEvictionWindowSeq()`

### `synchronized java.util.List<io.casehub.openclaw.context.ContextMessage> query(long since, java.time.Instant now)`

#### Parameters

- `since` (`long`)
- `now` (`java.time.Instant`)
