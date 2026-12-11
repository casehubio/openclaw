# io.casehub.openclaw.context.WindowContent

**Package:** `io.casehub.openclaw.context`

**Kind:** `record`

Query result returned by `ChannelContextWindowService.query`.

<p><b>Python SDK usage:</b>
<ol>
  <li>`agentHasAssociation = false` → skip injection silently (not yet wired)</li>
  <li>`since > currentWindowSeq` → service restarted; SDK resets cursor to 0
      and skips this turn</li>
  <li>`lastEvictionWindowSeq > since` → inject overflow notice (additive with messages)</li>
  <li>`messages` non-empty → format and inject as context</li>
  <li>`messages` empty AND `lastChannelActivity` older than TTL → inject idle notice</li>
</ol>

<p><b>Overflow and messages are additive</b> — both injected when overflow occurred but
newer messages still exist. Never use if/elif to choose between them.

## Fields

### `agentHasAssociation` (`boolean`)

### `currentWindowSeq` (`long`)

### `lastChannelActivity` (`java.time.Instant`)

### `lastEvictionWindowSeq` (`long`)

### `lastWindowSeq` (`long`)

### `messages` (`java.util.List<io.casehub.openclaw.context.ContextMessage>`)

## Record Components

### `agentHasAssociation` (`boolean`)

### `currentWindowSeq` (`long`)

service's `AtomicLong` value at query time — used by
                              SDK to detect a service restart (since > currentWindowSeq)

### `lastChannelActivity` (`java.time.Instant`)

`Instant.EPOCH` if no messages ever received on any
                              associated channel; never null

### `lastEvictionWindowSeq` (`long`)

`-1` if no eviction has occurred; otherwise the
                              `windowSeq` of the most recently evicted message
                              across all associated channels

### `lastWindowSeq` (`long`)

max windowSeq of returned messages; `since` if none returned

### `messages` (`java.util.List<io.casehub.openclaw.context.ContextMessage>`)

## Constructors

### `public WindowContent(java.util.List<io.casehub.openclaw.context.ContextMessage> messages, long lastEvictionWindowSeq, long lastWindowSeq, long currentWindowSeq, boolean agentHasAssociation, java.time.Instant lastChannelActivity)`

#### Parameters

- `messages` (`java.util.List<io.casehub.openclaw.context.ContextMessage>`)
- `lastEvictionWindowSeq` (`long`)
- `lastWindowSeq` (`long`)
- `currentWindowSeq` (`long`)
- `agentHasAssociation` (`boolean`)
- `lastChannelActivity` (`java.time.Instant`)

## Methods

### `public boolean agentHasAssociation()`

### `public long currentWindowSeq()`

### `public final boolean equals(java.lang.Object o)`

#### Parameters

- `o` (`java.lang.Object`)

### `public final int hashCode()`

### `public java.time.Instant lastChannelActivity()`

### `public long lastEvictionWindowSeq()`

### `public long lastWindowSeq()`

### `public java.util.List<io.casehub.openclaw.context.ContextMessage> messages()`

### `public static io.casehub.openclaw.context.WindowContent noAssociation()`

### `public final java.lang.String toString()`
