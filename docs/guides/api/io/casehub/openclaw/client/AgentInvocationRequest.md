# io.casehub.openclaw.client.AgentInvocationRequest

**Package:** `io.casehub.openclaw.client`

**Kind:** `record`

## Fields

### `agentId` (`java.lang.String`)

### `deliver` (`java.lang.String`)

### `message` (`java.lang.String`)

### `model` (`java.lang.String`)

### `sessionName` (`java.lang.String`)

### `timeoutSeconds` (`int`)

### `to` (`java.lang.String`)

### `wakeMode` (`java.lang.String`)

## Record Components

### `agentId` (`java.lang.String`)

### `deliver` (`java.lang.String`)

### `message` (`java.lang.String`)

### `model` (`java.lang.String`)

### `sessionName` (`java.lang.String`)

### `timeoutSeconds` (`int`)

### `to` (`java.lang.String`)

### `wakeMode` (`java.lang.String`)

## Constructors

### `public AgentInvocationRequest(java.lang.String message, java.lang.String agentId, java.lang.String deliver, java.lang.String to, java.lang.String model, int timeoutSeconds, java.lang.String sessionName, java.lang.String wakeMode)`

#### Parameters

- `message` (`java.lang.String`)
- `agentId` (`java.lang.String`)
- `deliver` (`java.lang.String`)
- `to` (`java.lang.String`)
- `model` (`java.lang.String`)
- `timeoutSeconds` (`int`)
- `sessionName` (`java.lang.String`)
- `wakeMode` (`java.lang.String`)

## Methods

### `public java.lang.String agentId()`

### `public java.lang.String deliver()`

### `public final boolean equals(java.lang.Object o)`

#### Parameters

- `o` (`java.lang.Object`)

### `static io.casehub.openclaw.client.AgentInvocationRequest forWebhook(java.lang.String message, java.lang.String agentId, java.lang.String to, java.lang.String model, int timeoutSeconds, java.lang.String sessionName, java.lang.String wakeMode)`

Factory for the only delivery mode casehub-openclaw uses. Callers must not
construct AgentInvocationRequest directly — use this factory to prevent
accidental use of a different deliver value. Package-private visibility
enforces this: callers outside this package must go through
String, String, int).

sessionName: maps to OpenClaw's session_name (Python SDK). JSON field name is
"sessionName" (camelCase), consistent with other OpenClaw fields (agentId,
timeoutSeconds). If OpenClaw's HTTP API uses snake_case instead, add

#### Parameters

- `message` (`java.lang.String`)
- `agentId` (`java.lang.String`)
- `to` (`java.lang.String`)
- `model` (`java.lang.String`)
- `timeoutSeconds` (`int`)
- `sessionName` (`java.lang.String`)
- `wakeMode` (`java.lang.String`)

### `public final int hashCode()`

### `public java.lang.String message()`

### `public java.lang.String model()`

### `public java.lang.String sessionName()`

### `public int timeoutSeconds()`

### `public java.lang.String to()`

### `public final java.lang.String toString()`

### `public java.lang.String wakeMode()`
