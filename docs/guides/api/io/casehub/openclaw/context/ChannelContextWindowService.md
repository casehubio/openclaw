# io.casehub.openclaw.context.ChannelContextWindowService

**Package:** `io.casehub.openclaw.context`

**Kind:** `class`

Manages per-channel ring buffers of recent Qhorus channel activity and
answers per-agent context queries.

<p>Association is two-phase and ordering-independent:
<ul>
  <li>`.bindAgent` registers which case an agent handles.
  <li>`.bindChannel` registers which channels belong to a case and
      initialises the ring buffer so `.add` can proceed immediately.
  <li>`.query` joins the two maps at read time — no coordination needed between callers.
</ul>

<p>`.unbindAgent` is called by OpenClawWorkerStatusListener on worker completion
to release the agentToCase entry. The caseChannels entry is retained until TTL eviction.

## Fields

### `agentToCase` (`java.util.concurrent.ConcurrentHashMap<java.lang.String,java.util.UUID>`)

### `buffers` (`java.util.concurrent.ConcurrentHashMap<java.util.UUID,io.casehub.openclaw.context.ChannelRingBuffer>`)

### `caseChannels` (`java.util.concurrent.ConcurrentHashMap<java.util.UUID,java.util.Set<java.util.UUID>>`)

### `maxMessagesPerChannel` (`int`)

### `ttl` (`java.time.Duration`)

### `windowSeq` (`java.util.concurrent.atomic.AtomicLong`)

## Constructors

### `public ChannelContextWindowService()`

## Methods

### `public void add(MessageReceivedEvent event)`

Ingests a Qhorus message into the ring buffer for its channel.
Silent no-op if bindChannel() has not been called for this channelId.
Called by ChannelContextWindowObserver on every dispatched Qhorus message.

#### Parameters

- `event` (`MessageReceivedEvent`)

### `public void bindAgent(java.lang.String agentId, java.util.UUID caseId)`

Registers which case this agent handles. Called by OpenClawWorkerProvisioner.provision().
Ordering-independent with bindChannel() — the service joins at query time.
Last-write-wins: a second call for the same agentId overwrites the first.

#### Parameters

- `agentId` (`java.lang.String`)
- `caseId` (`java.util.UUID`)

### `public void bindChannel(java.util.UUID caseId, java.util.UUID channelId)`

Registers a channel under a case and initialises its ring buffer.
Called by OpenClawCaseChannelProvider.openChannel().
Idempotent — safe to call multiple times for the same (caseId, channelId).

#### Parameters

- `caseId` (`java.util.UUID`)
- `channelId` (`java.util.UUID`)

### `public void closeCase(java.util.UUID caseId)`

Removes all channel associations and ring buffers for a closed case.
Called by OpenClawWorkerStatusListener.onWorkerCompleted() after unbindAgent().

<p>Any late messages arriving after closeCase() silently no-op in add() — the buffer
is gone, add() guards on null and returns immediately. This is the correct behaviour:
messages arriving after case close are unobservable and should be discarded.

#### Parameters

- `caseId` (`java.util.UUID`)

### `public void evictExpired()`

Eagerly evicts TTL-expired entries from all buffers. Called by EvictionScheduler.

### `public io.casehub.openclaw.context.WindowContent query(java.lang.String agentId, long since)`

Returns buffered channel context for the given agent since the cursor.

<p>Returns `WindowContent.noAssociation()` if bindAgent() has not been called.
Returns an associated empty window if bindAgent() was called but no channels are
bound yet via bindChannel() — this is a transient state in the normal engine flow.

#### Parameters

- `agentId` (`java.lang.String`)
- `since` (`long`)

### `public void unbindAgent(java.lang.String agentId)`

Removes the agent's case association. Called by OpenClawWorkerStatusListener.onWorkerCompleted().
The caseChannels entry is retained briefly — call closeCase() when the case is fully closed.

#### Parameters

- `agentId` (`java.lang.String`)
