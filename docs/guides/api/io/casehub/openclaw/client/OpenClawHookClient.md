# io.casehub.openclaw.client.OpenClawHookClient

**Package:** `io.casehub.openclaw.client`

**Kind:** `class`

## Fields

### `config` (`io.casehub.openclaw.client.OpenClawClientConfig`)

### `gatewayClient` (`io.casehub.openclaw.client.OpenClawGatewayClient`)

### `sessions` (`java.util.concurrent.ConcurrentHashMap<java.lang.String,io.casehub.openclaw.client.OpenClawSession>`)

## Constructors

### `public OpenClawHookClient(io.casehub.openclaw.client.OpenClawGatewayClient gatewayClient, io.casehub.openclaw.client.OpenClawClientConfig config)`

#### Parameters

- `gatewayClient` (`io.casehub.openclaw.client.OpenClawGatewayClient`)
- `config` (`io.casehub.openclaw.client.OpenClawClientConfig`)

## Methods

### `public void deregisterSession(java.lang.String agentId)`

#### Parameters

- `agentId` (`java.lang.String`)

### `public java.util.Optional<io.casehub.openclaw.client.OpenClawSession> findSession(java.lang.String agentId)`

#### Parameters

- `agentId` (`java.lang.String`)

### `public void invoke(java.lang.String agentId, java.lang.String message, java.lang.String model, int timeoutSeconds)`

Invokes an OpenClaw agent via the hook API using webhook delivery.
The delivery URL is taken from the registered session's webhookUrl.
The agent must have a registered session (agentId → sessionKey + webhookUrl).

#### Parameters

- `agentId` (`java.lang.String`) — OpenClaw agent identifier
- `message` (`java.lang.String`) — prompt to deliver to the agent
- `model` (`java.lang.String`) — Claude model to use; null or blank uses the configured default
- `timeoutSeconds` (`int`) — invocation timeout; 0 uses the configured default

#### Throws

- `OpenClawInvocationException` — if no session is registered or the gateway returns non-2xx

### `public void invoke(java.lang.String agentId, java.lang.String message, java.lang.String model, int timeoutSeconds, java.lang.String deliveryUrl)`

Invokes an OpenClaw agent via the hook API using an explicit delivery URL.
The registered session's sessionKey is still used for authentication.
Use this overload when the delivery target differs from the session's default webhook URL
(e.g. the oversight delivery endpoint for a gate invocation).

#### Parameters

- `agentId` (`java.lang.String`) — OpenClaw agent identifier
- `message` (`java.lang.String`) — prompt to deliver to the agent
- `model` (`java.lang.String`) — Claude model to use; null or blank uses the configured default
- `timeoutSeconds` (`int`) — invocation timeout; 0 uses the configured default
- `deliveryUrl` (`java.lang.String`) — the webhook URL OpenClaw will POST the result to

#### Throws

- `OpenClawInvocationException` — if no session is registered or the gateway returns non-2xx

### `public void invokeDirect(java.lang.String agentId, java.lang.String message, java.lang.String model, int timeoutSeconds, java.lang.String deliveryUrl)`

Invokes an OpenClaw agent via the hook API without requiring a registered session.
Auth is handled by the gateway bearer token from `OpenClawClientConfig`.
`sessionName` is null — OpenClaw accepts this (`@JsonInclude(NON_NULL)`).

<p>Designed for the direct-call pattern where each invocation uses a unique
delivery URL (including a correlationId). Persistent sessions are a category
mismatch for per-invocation URLs.

#### Parameters

- `agentId` (`java.lang.String`)
- `message` (`java.lang.String`)
- `model` (`java.lang.String`)
- `timeoutSeconds` (`int`)
- `deliveryUrl` (`java.lang.String`)

### `private void invokeInternal(java.lang.String agentId, java.lang.String message, java.lang.String model, int timeoutSeconds, java.lang.String deliveryUrl, java.lang.String sessionKey)`

#### Parameters

- `agentId` (`java.lang.String`)
- `message` (`java.lang.String`)
- `model` (`java.lang.String`)
- `timeoutSeconds` (`int`)
- `deliveryUrl` (`java.lang.String`)
- `sessionKey` (`java.lang.String`)

### `public void registerSession(java.lang.String agentId, java.lang.String sessionKey, java.lang.String webhookUrl)`

#### Parameters

- `agentId` (`java.lang.String`)
- `sessionKey` (`java.lang.String`)
- `webhookUrl` (`java.lang.String`)

### `public void wake(java.lang.String agentId, java.lang.String message)`

Wakes an OpenClaw agent with a lightweight message event. Does not require a
registered session — wake is used for heartbeat-initiated flows, not in-case steps.

#### Parameters

- `agentId` (`java.lang.String`) — OpenClaw agent identifier
- `message` (`java.lang.String`) — wake message to deliver

#### Throws

- `OpenClawInvocationException` — if the gateway returns non-2xx
