# OpenRouter API Key Proxy for n8n

An n8n workflow that proxies OpenAI-compatible API requests to OpenRouter,
hiding your API key from the calling application. Designed for AI agent
setups where the agent runtime should not have access to cloud API keys.

## Threat Model

Local AI agents (OpenClaw, LangChain, CrewAI, etc.) typically hold API keys
for cloud LLMs and search APIs. If the agent is compromised via prompt
injection or malware, those keys can be exfiltrated.

This workflow moves the API key to an n8n instance on a separate machine.
The agent calls n8n webhook endpoints instead of OpenRouter directly. The
key never touches the agent's host — not on disk, not in memory.

**What this prevents:** Key exfiltration. A compromised agent cannot steal
the API key because it doesn't have it.

**What this doesn't prevent:** Key abuse. A compromised agent can still make
requests through the proxy. Mitigate with rate limiting (see Future Work).

## Architecture

```
Agent Host                     n8n Host
+-----------+   Webhook call  +-----------------------+   HTTPS   +------------+
| AI Agent  |---------------->| n8n Proxy Workflow    |---------->| OpenRouter |
|           |<----------------|  (injects API key)    |<----------|            |
+-----------+   JSON response +-----------------------+           +------------+
                               API key lives here only
```

## Setup

### 1. Import the Workflow

1. In n8n, go to Workflows > Import from File
2. Select `openrouter-proxy-workflow.json`

### 2. Create Credentials

Create each credential **from inside the node that uses it** — this avoids
confusion when multiple Header Auth credentials show identical type names in
the dropdown.

**Webhook node** — click the node, open the credential selector, create new:
- Type: Header Auth
- Header Name: `Authorization`
- Header Value: `Bearer <your-proxy-token>`

Generate the proxy token: `openssl rand -hex 32`

**Forward to OpenRouter node** — same process, create new:
- Type: Header Auth
- Header Name: `Authorization`
- Header Value: `Bearer <your-openrouter-api-key>`

### 3. Activate

Publish (activate) the workflow. The webhook endpoint won't accept requests
until the workflow is active.

### 4. Configure Your Agent

Point your agent's OpenRouter base URL at the n8n webhook:

```
http://<n8n-host>:5678/webhook/openrouter-proxy/v1
```

The agent appends `/chat/completions` to this URL, making the full path:

```
http://<n8n-host>:5678/webhook/openrouter-proxy/v1/chat/completions
```

Set the agent's API key to your **proxy token** (NOT the OpenRouter key).
The agent sends `Authorization: Bearer <proxy-token>` to n8n, and n8n
replaces it with the real OpenRouter key for the upstream call.

### 5. Test

```bash
curl -X POST http://<n8n-host>:5678/webhook/openrouter-proxy/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <your-proxy-token>" \
  -d '{
    "model": "google/gemini-2.0-flash-001",
    "messages": [{"role": "user", "content": "Say hello in one sentence."}],
    "max_tokens": 50
  }'
```

Expected: standard OpenAI-format response with `choices[0].message.content`.

## How It Works

1. **Webhook** receives POST, validates the proxy auth token
2. **HTTP Request** forwards the request body to OpenRouter with the real API key

The webhook uses `responseMode: "lastNode"` — the HTTP Request node's parsed
JSON output is returned directly as the webhook response. No extra nodes needed.

Error responses from OpenRouter are passed through via `onError: continueRegularOutput`.

## Security Notes

- The proxy token is a shared secret between the agent and n8n. It is NOT
  the OpenRouter API key. If the agent is compromised, the proxy token leaks
  but the OpenRouter key stays safe on the n8n host.
- Use a network-level transport (Tailscale, VPN, private LAN) between the
  agent and n8n. The webhook uses HTTP, not HTTPS — the transport layer
  provides encryption.
- Do NOT expose the n8n management API to the agent host. The agent should
  only be able to call webhook endpoints, never modify workflows.

## Future Work

- Rate limiting: add a Function node to cap requests/hour, return 429 on excess
- Usage logging: log timestamp, model, token count to a database or file
- Anomaly alerting: send Telegram/Slack notification on usage spikes
- Multi-provider: route different models to different upstream APIs

---

Built by [Keith Brodie](https://github.com/KeithBrodie) with [Claude Code](https://claude.ai/claude-code).
