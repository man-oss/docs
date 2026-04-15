## Overview

OpenClaw is a personal AI assistant platform built in TypeScript (Node.js) with native mobile and desktop companion apps. The architecture centers on a single persistent **Gateway** daemon that owns all messaging channels and AI model connections, with control-plane clients and device nodes attaching over a WebSocket JSON protocol.

```
                    ┌─────────────────────────────────────────────────────┐
                    │                   OpenClaw Gateway                   │
                    │           (Node.js, single process per host)         │
                    │                                                       │
                    │  ┌───────────┐  ┌───────────┐  ┌────────────────┐  │
                    │  │ Channels  │  │  Agents   │  │  HTTP+WS API   │  │
                    │  │ (plugins) │  │ (AI loop) │  │  port 18789    │  │
                    │  └───────────┘  └───────────┘  └────────────────┘  │
                    │  ┌──────────────────────────────────────────────┐   │
                    │  │            Storage (~/.openclaw/)            │   │
                    │  │  config.json  sessions/  workspace/          │   │
                    │  └──────────────────────────────────────────────┘   │
                    └─────────────────────────────────────────────────────┘
                         ▲         ▲          ▲             ▲
                         │         │          │             │
                    ┌────┘  ┌──────┘   ┌──────┘   ┌────────┘
                    │       │          │           │
              macOS app   iOS/Android  CLI/TUI  Web Control UI
              (Swift)     (native)   (Node.js)  (Vanilla JS)
                    │       │          │           │
                    └───────┴──────────┴───────────┘
                                 WS + JSON
```

---

## Repository Structure

```
openclaw/
├── src/                  # Core TypeScript source (Node.js gateway + CLI)
│   ├── gateway/          # Gateway server (WS, HTTP, agent dispatch, session mgmt)
│   ├── cli/              # CLI commands, TUI, respawn logic
│   ├── agents/           # AI agent loop, model auth, session store
│   ├── auto-reply/       # Inbound message routing, reply pipeline
│   ├── channels/         # Channel plugin framework
│   ├── config/           # Config schema (Zod), validation, migrations
│   ├── infra/            # Cross-cutting: bonjour, ports, heartbeat, updates
│   ├── plugins/          # Plugin loader, manifest, SDK
│   ├── logging/          # Structured Pino-like logger, subsystem loggers
│   ├── memory/           # Vector memory (LanceDB/SQLite-Vec) + embedding
│   ├── cron/             # Scheduled job engine
│   ├── browser/          # Playwright-based browser automation
│   ├── tui/              # Terminal UI (blessed-based)
│   └── web/              # WhatsApp Web (Baileys) channel subsystem
├── extensions/           # Bundled channel plugins (Discord, Telegram, Slack, …)
├── apps/
│   ├── ios/              # iOS companion app (Swift/SwiftUI)
│   ├── android/          # Android companion app (Kotlin/Compose)
│   └── macos/            # macOS menu-bar app (Swift/SwiftUI)
├── apps/shared/OpenClawKit/  # Shared Swift package (protocol models, chat UI)
├── Swabble/              # macOS speech CLI (Swift Package Manager)
├── ui/                   # Web Control UI (vanilla TypeScript, no framework)
├── skills/               # Built-in skill definitions (SKILL.md + scripts)
├── Dockerfile            # Production image
├── docker-compose.yml    # Two services: gateway + CLI sidecar
└── src/entry.ts          # CLI entrypoint (respawn + arg normalization)
```

---

## Core Components

### 1. Gateway Daemon (`src/gateway/`)

The Gateway is the single authoritative process per host. It runs as:

```
node dist/index.js gateway --bind lan --port 18789
```

Key responsibilities:

| Subsystem | File(s) | Description |
|-----------|---------|-------------|
| HTTP + WS server | `src/gateway/server-http.ts`, `src/gateway/server/ws-connection.ts` | Hono-based HTTP; ws connection lifecycle |
| Protocol validation | `src/gateway/protocol/index.ts` | AJV validators compiled from TypeBox schemas |
| Request dispatch | `src/gateway/server/ws-connection/message-handler.ts` | Routes `req:*` to handler methods |
| Server methods | `src/gateway/server-methods/` | One file per logical domain: `agent.ts`, `chat.ts`, `cron.ts`, `sessions.ts`, … |
| Agent runner | `src/gateway/server-methods/agent.ts` | Invokes AI agent loop, emits streaming `event:agent` |
| Config management | `src/gateway/config-reload.ts` | Hot-reload of config.json with snapshot broadcast |
| Canvas host | `src/gateway/control-ui.ts` | Static+dynamic HTML UI at `/__openclaw__/canvas/` |
| OpenAI HTTP API | `src/gateway/openai-http.ts` | Drop-in `/v1/chat/completions` endpoint |
| OpenResponses API | `src/gateway/openresponses-http.ts` | OpenAI Responses API-compatible endpoint |
| Session utilities | `src/gateway/session-utils.ts` | Session CRUD, compaction, patch operations |
| Discovery | `src/gateway/server-discovery.ts` | Bonjour/mDNS announcement |
| Authentication | `src/gateway/auth.ts`, `src/gateway/auth-rate-limit.ts` | Token auth + rate-limiting |

#### Gateway startup sequence (`src/index.ts`)

```typescript
loadDotEnv({ quiet: true });
normalizeEnv();
ensureOpenClawCliOnPath();
enableConsoleCapture();    // Capture console.* into structured logs
assertSupportedRuntime();  // Node.js version guard
const program = buildProgram(); // Commander program
```

When `isMain`, installs unhandled rejection handlers and calls `program.parseAsync()`.

### 2. CLI Entry and Respawn (`src/entry.ts`)

The CLI entry point handles a **process respawn pattern** to inject the `--disable-warning=ExperimentalWarning` Node flag (which cannot be set via `NODE_OPTIONS`):

```typescript
// src/entry.ts
if (!ensureExperimentalWarningSuppressed()) {
  const parsed = parseCliProfileArgs(process.argv);
  if (parsed.profile) {
    applyCliProfileEnv({ profile: parsed.profile });
    process.argv = parsed.argv;
  }
  import("./cli/run-main.js").then(({ runCli }) => runCli(process.argv));
}
```

Respawn is skipped when `OPENCLAW_NO_RESPAWN=1` or `OPENCLAW_NODE_OPTIONS_READY=1` are set, or when argv contains flags that indicate tool invocations (see `src/cli/respawn-policy.ts`).

### 3. WebSocket Protocol (`src/gateway/protocol/`)

All control-plane communication uses a typed JSON protocol over WebSocket:

**Frame types:**
- `connect` – mandatory first frame; includes device identity, auth token, role
- `req` – `{type:"req", id, method, params}` – client sends a request
- `res` – `{type:"res", id, ok, payload|error}` – gateway responds
- `event` – `{type:"event", event, payload, seq?, stateVersion?}` – server push

**Server events emitted:**
- `tick` – periodic heartbeat
- `agent` – streaming AI agent output
- `chat` – chat message delivery
- `presence` – user/channel presence changes
- `shutdown` – graceful shutdown signal
- `health` – health status

**Validation:** All frames validated with AJV against TypeBox-derived schemas at `src/gateway/protocol/schema/`. The `PROTOCOL_VERSION` constant (`src/gateway/protocol/schema/frames.ts`) guards version compatibility.

**Idempotency:** Side-effecting methods (`send`, `agent`) require an idempotency key; the gateway maintains a short-lived deduplication cache.

### 4. Channel Plugin System (`src/channels/`, `extensions/`)

Channels are implemented as plugins with a uniform interface:

```
extensions/
├── discord/          # Discord.js-based
├── telegram/         # grammY-based
├── slack/            # Bolt SDK
├── whatsapp/         # Baileys (WhatsApp Web)
├── signal/           # signal-cli sidecar
├── matrix/           # matrix-js-sdk
├── imessage/         # BlueBubbles / AppleScript
├── feishu/           # Feishu/Lark API
├── msteams/          # Bot Framework
├── irc/              # node-irc
├── nostr/            # nostr protocol
├── tlon/             # Urbit/Tlon
├── googlechat/       # Google Chat API
├── zalo/             # Zalo OA API
└── ...
```

Each extension exports a plugin manifest (`openclaw.plugin.json`) and registers:
- `channel` adapter (inbound monitor + outbound sender)
- Onboarding wizard steps
- Optional agent tools (e.g., `discord-actions`, `telegram-actions`)

Core plugin loader: `src/plugins/loader.ts`  
Plugin SDK: `src/plugin-sdk/index.ts`  
Channel registry: `src/channels/registry.ts`

### 5. Agent Loop (`src/agents/`)

The AI agent subsystem manages model selection, session state, tool execution, and context compaction:

```
src/agents/
├── pi-embedded-runner/       # Core "Pi" embedded agent loop
│   ├── run.ts                # Main run loop
│   ├── run/attempt.ts        # Single attempt execution (46KB - core logic)
│   ├── compact.ts            # Context compaction
│   └── system-prompt.ts      # System prompt assembly
├── pi-embedded-subscribe.ts  # Streaming event subscriber
├── pi-tools.ts               # Tool definitions exposed to AI
├── bash-tools.exec.ts        # Shell execution tools (36KB)
├── model-selection.ts        # Model/provider resolution
├── auth-profiles/            # API key and OAuth profile management
├── sandbox/                  # Docker/process sandboxing
├── skills/                   # Skill loading and workspace injection
└── memory-search.ts          # Memory retrieval integration
```

**Agent execution flow:**

```
inbound message
      ↓
src/auto-reply/reply/get-reply-run.ts
      ↓
src/auto-reply/reply/agent-runner.ts
      ↓
src/agents/pi-embedded-runner/run.ts
      ↓ (calls AI provider)
src/agents/pi-embedded-runner/run/attempt.ts
      ↓ (tool calls)
src/agents/pi-tools.ts → bash-tools, browser-tool, memory-tool, …
      ↓ (stream back)
src/agents/pi-embedded-subscribe.ts
      ↓
outbound delivery
```

### 6. Auto-Reply Pipeline (`src/auto-reply/`)

The message routing and reply pipeline:

```
src/auto-reply/reply/
├── get-reply.ts               # Entry point: route + run
├── get-reply-run.ts           # Agent execution path
├── get-reply-directives.ts    # Directive (slash command) handling
├── agent-runner.ts            # Manages agent session lifecycle
├── session.ts                 # Per-session state management
├── queue/                     # Message queue (drain.ts, enqueue.ts)
├── directive-handling/        # Level/model/config directives
└── reply-dispatcher.ts        # Outbound delivery multiplexer
```

Inbound messages flow through:
1. Channel monitor emits inbound event
2. `src/auto-reply/reply/get-reply.ts` dispatches based on message type
3. For AI messages: session lookup → queue enqueue → drain → agent run → delivery
4. For slash commands: directive parser → command handler → direct response

### 7. Session Management (`src/config/sessions/`)

Sessions store the conversation transcript, metadata, and usage tracking:

- **Session key** (`src/config/sessions/session-key.ts`): Identifies a conversation (channel + participant + thread)
- **Session store** (`src/config/sessions/store.ts`): File-based JSON storage at `~/.openclaw/sessions/`
- **Compaction** (`src/agents/pi-embedded-runner/compact.ts`): Summarizes old context to stay within token limits
- **Pruning** (`src/config/sessions/store.pruning.ts`): Deletes stale sessions by age/count

```typescript
// Resolving a session key from channel context
import { resolveSessionKey, loadSessionStore, saveSessionStore } from "./config/sessions.js";
```

### 8. Configuration System (`src/config/`)

Dual-schema configuration:

- **Runtime types** (`src/config/types.*.ts`): TypeScript interfaces
- **Zod validation** (`src/config/zod-schema.ts`): Runtime validation of `~/.openclaw/config.json`
- **Defaults** (`src/config/defaults.ts`): All default values
- **Legacy migrations** (`src/config/legacy.migrations.*.ts`): Automatic config upgrades

Config file location: `~/.openclaw/config.json` (customizable via `OPENCLAW_CONFIG_DIR`).

The gateway hot-reloads config on file change: `src/gateway/config-reload.ts`:

```typescript
// Config reload broadcasts a snapshot to all connected clients
await configReload({ server, config: newConfig, reason: "file-change" });
```

### 9. Logging System (`src/logging/`)

Structured logging built on a Pino-like interface:

```typescript
// src/logging/logger.ts
export function getLogger(): PinoLikeLogger  // File logger
export function getChildLogger(bindings): PinoLikeLogger

// src/logging/subsystem.ts
export function createSubsystemLogger(subsystem: string): SubsystemLogger
```

- **Console output**: Themed with `src/terminal/theme.ts`
- **File logging**: Daily rolling files at `~/.openclaw/logs/openclaw-YYYY-MM-DD.log`
- **Log level**: Controlled by `OPENCLAW_LOG_LEVEL` or `openclaw.logging.level` in config
- **Subsystem filtering**: Per-subsystem console suppression via `setConsoleSubsystemFilter`
- **Log redaction**: Sensitive values stripped in `src/logging/redact.ts`

```typescript
// Verbose mode toggling (src/globals.ts)
export function setVerbose(v: boolean)
export function shouldLogVerbose(): boolean  // true if verbose OR file debug enabled
```

### 10. Memory System (`src/memory/`)

Vector-backed long-term memory for agent context:

```
src/memory/
├── manager.ts              # Main memory manager (embed + store + search)
├── manager-sync-ops.ts     # File scanning and indexing (34KB)
├── manager-embedding-ops.ts # Embedding batch management
├── embeddings.ts           # Provider-agnostic embedding interface
├── embeddings-openai.ts    # OpenAI embeddings
├── embeddings-voyage.ts    # Voyage AI embeddings
├── embeddings-gemini.ts    # Gemini embeddings
├── qmd-manager.ts          # Query-Modify-Delete manager (42KB)
└── search-manager.ts       # Hybrid search (vector + keyword)
```

Backend: `extensions/memory-lancedb/` (LanceDB) or `sqlite-vec` (built-in).

### 11. Node System (Mobile/Desktop clients)

Nodes are devices that connect to the Gateway with `role: "node"` and expose hardware capabilities:

**iOS** (`apps/ios/Sources/`):
- `Gateway/GatewayConnectionController.swift` – WebSocket connection management
- `Model/NodeAppModel.swift` – 80KB central state model
- `Voice/TalkModeManager.swift` – Voice mode (STT+TTS pipeline)
- `Camera/CameraController.swift` – Camera capture

**Android** (`apps/android/app/src/main/java/ai/openclaw/android/`):
- `NodeRuntime.kt` – 25KB Node.js bridge runtime
- `gateway/GatewaySession.kt` – WebSocket session management
- `voice/TalkModeManager.kt` – 42KB voice pipeline

**macOS** (`apps/macos/Sources/OpenClaw/`):
- `NodeMode/MacNodeRuntime.swift` – 41KB macOS-side node runtime
- `GatewayProcessManager.swift` – Bundled gateway lifecycle

Node commands exposed to the agent include: `canvas.*`, `camera.*`, `screen.record`, `location.get`, `audio.*`, `sms.*`, `contacts.*`.

### 12. Cron System (`src/cron/`)

Scheduled job engine with persistence:

```
src/cron/service/
├── jobs.ts       # Job scheduling and execution
├── timer.ts      # Timer management (19KB)
├── store.ts      # Persistent job store (13KB)
└── ops.ts        # CRUD operations
```

Jobs run in isolated agent sessions; delivery targets are resolved per-job. Supports one-shot and recurring jobs (cron expressions). Gateway exposes cron over WS via `src/gateway/server-methods/cron.ts`.

---

## Data Flow: Inbound Message → AI Response

```
1. Channel plugin monitor (e.g., extensions/telegram/src/channel.ts)
   │  emits: WebInboundMessage or plugin inbound event
   ▼
2. src/auto-reply/reply/get-reply.ts
   │  resolves session key, checks allowlists, deduplicates
   ▼
3. src/auto-reply/reply/queue/enqueue.ts
   │  adds to per-session FIFO queue
   ▼
4. src/auto-reply/reply/queue/drain.ts
   │  drains sequentially, one run per session at a time
   ▼
5. src/auto-reply/reply/agent-runner.ts
   │  loads config, resolves model, builds system prompt
   ▼
6. src/agents/pi-embedded-runner/run/attempt.ts
   │  calls AI provider API (Anthropic/OpenAI/Google/etc.)
   │  handles tool calls, compaction, retries
   ▼
7. src/agents/pi-embedded-subscribe.ts
   │  streams text chunks back; applies block-reply pipeline
   ▼
8. src/infra/outbound/deliver.ts
   │  resolves delivery targets, applies chunking
   ▼
9. Channel plugin outbound (e.g., extensions/telegram/src/channel.ts)
   │  sends message via channel API
   ▼
10. Delivery complete → session transcript updated
```

---

## Docker Deployment

Two services defined in `docker-compose.yml`:

| Service | Purpose | Port |
|---------|---------|------|
| `openclaw-gateway` | Gateway daemon | `18789` (WS/HTTP), `18790` (bridge) |
| `openclaw-cli` | Interactive CLI sidecar | (stdin/stdout only) |

Both share volumes:
- `$OPENCLAW_CONFIG_DIR → /home/node/.openclaw` – config + auth credentials
- `$OPENCLAW_WORKSPACE_DIR → /home/node/.openclaw/workspace` – agent workspace

Gateway startup command in Docker:
```yaml
command: ["node", "dist/index.js", "gateway", "--bind", "lan", "--port", "18789"]
```

`docker-setup.sh` generates a `.env` + `docker-compose.extra.yml` for APT package injection and volume customization, validated to be Bash 3.2-compatible (no associative arrays).

---

## Deployment Topologies

### 1. Local (same machine)
CLI/app connects to `127.0.0.1:18789`. Discovery via Bonjour (`src/infra/bonjour.ts`).

### 2. Remote over Tailscale / SSH tunnel
```bash
ssh -N -L 18789:127.0.0.1:18789 user@host
```
Same protocol; TLS + certificate pinning available (`src/infra/tls/gateway.ts`).

### 3. Docker (headless server)
Gateway in container, CLI or macOS app connects over LAN or tunnel.

### 4. macOS bundled gateway
`apps/macos/Sources/OpenClaw/GatewayProcessManager.swift` manages lifecycle of a bundled gateway binary as a child process, with launchd launch agent option.

---

## Key Environment Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `OPENCLAW_GATEWAY_TOKEN` | – | Bearer token for WS authentication |
| `OPENCLAW_CONFIG_DIR` | `~/.openclaw` | Config + credential directory |
| `OPENCLAW_WORKSPACE_DIR` | `~/.openclaw/workspace` | Agent workspace root |
| `OPENCLAW_GATEWAY_PORT` | `18789` | Gateway listen port |
| `OPENCLAW_GATEWAY_BIND` | `lan` | Bind address (`lan`, `lan-only`, `127.0.0.1`, `0.0.0.0`) |
| `OPENCLAW_LOG_LEVEL` | `info` | Log level for file logger |
| `OPENCLAW_NO_RESPAWN` | – | Skip Node process respawn |
| `OPENCLAW_NODE_OPTIONS_READY` | – | Internal respawn guard |
| `OPENCLAW_DOCKER_APT_PACKAGES` | – | Extra APT packages for Docker build |
| `CLAUDE_AI_SESSION_KEY` | – | Anthropic session credential |

---

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Runtime | Node.js (ESM), TypeScript |
| CLI framework | Commander.js |
| HTTP server | Hono |
| WebSocket | `ws` library |
| Schema validation | TypeBox + AJV |
| Config validation | Zod |
| Structured logging | Custom Pino-like (`src/logging/logger.ts`) |
| Testing | Vitest (unit + e2e) |
| AI SDKs | Anthropic SDK, OpenAI SDK, Google Generative AI |
| Browser automation | Playwright |
| WhatsApp | `@whiskeysockets/baileys` |
| Vector memory | LanceDB, `sqlite-vec` |
| iOS/macOS | Swift + SwiftUI |
| Android | Kotlin + Jetpack Compose |
| Web UI | Vanilla TypeScript (no framework) |
| Package manager | pnpm (workspace) |
| Containerization | Docker + Docker Compose |

---

## Extension API Surface

The `src/extensionAPI.ts` barrel exports the stable surface for extension/plugin authors:

```typescript
// src/extensionAPI.ts
export { resolveAgentDir, resolveAgentWorkspaceDir } from "./agents/agent-scope.ts";
export { DEFAULT_MODEL, DEFAULT_PROVIDER } from "./agents/defaults.ts";
export { resolveAgentIdentity } from "./agents/identity.ts";
export { resolveThinkingDefault } from "./agents/model-selection.ts";
export { runEmbeddedPiAgent } from "./agents/pi-embedded.ts";
export { resolveAgentTimeoutMs } from "./agents/timeout.ts";
export { ensureAgentWorkspace } from "./agents/workspace.ts";
export { resolveStorePath, loadSessionStore, saveSessionStore, resolveSessionFilePath }
  from "./config/sessions.ts";
```

The Plugin SDK (`src/plugin-sdk/index.ts`) provides the contract for extension modules including channel adapters, provider authentication, tool registration, and onboarding flow integration.