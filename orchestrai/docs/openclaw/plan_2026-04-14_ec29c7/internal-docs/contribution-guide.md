---

## Table of Contents

1. [Community & Contacts](#community--contacts)
2. [Maintainers](#maintainers)
3. [Prerequisites](#prerequisites)
4. [Repository Layout](#repository-layout)
5. [Development Setup](#development-setup)
6. [Build System](#build-system)
7. [Code Quality — Linting & Formatting](#code-quality--linting--formatting)
8. [Testing](#testing)
9. [Pre-Commit Hooks](#pre-commit-hooks)
10. [Key Architectural Patterns](#key-architectural-patterns)
11. [Submitting a Pull Request](#submitting-a-pull-request)
12. [AI-Assisted Contributions](#ai-assisted-contributions)
13. [Current Focus Areas](#current-focus-areas)
14. [Security Vulnerabilities](#security-vulnerabilities)

---

## Community & Contacts

| Channel | Link |
|---|---|
| GitHub | https://github.com/man-oss/openclaw |
| Discord | https://discord.gg/qkhbAGHRBT (#setup-help for questions) |
| X/Twitter | [@steipete](https://x.com/steipete) / [@openclaw](https://x.com/openclaw) |
| Issues | https://github.com/openclaw/openclaw/issues |
| Discussions | https://github.com/openclaw/openclaw/discussions |

---

## Maintainers

| Name | Area | GitHub | X |
|---|---|---|---|
| Peter Steinberger | Benevolent Dictator | [@steipete](https://github.com/steipete) | [@steipete](https://x.com/steipete) |
| Shadow | Discord subsystem, Discord admin | [@thewilloftheshadow](https://github.com/thewilloftheshadow) | [@4shad0wed](https://x.com/4shad0wed) |
| Vignesh | Memory (QMD), formal modeling, TUI, IRC | [@vignesh07](https://github.com/vignesh07) | [@_vgnsh](https://x.com/_vgnsh) |
| Jos | Telegram, API, Nix mode | [@joshp123](https://github.com/joshp123) | [@jjpcodes](https://x.com/jjpcodes) |
| Ayaan Zaidi | Telegram subsystem, iOS app | [@obviyus](https://github.com/obviyus) | [@0bviyus](https://x.com/0bviyus) |
| Tyler Yust | Agents/subagents, cron, BlueBubbles, macOS app | [@tyler6204](https://github.com/tyler6204) | [@tyleryust](https://x.com/tyleryust) |
| Mariano Belinky | iOS app, Security | [@mbelinky](https://github.com/mbelinky) | [@belimad](https://x.com/belimad) |
| Seb Slight | Docs, Agent Reliability, Runtime Hardening | [@sebslight](https://github.com/sebslight) | [@sebslig](https://x.com/sebslig) |
| Christoph Nakazawa | JS Infra | [@cpojer](https://github.com/cpojer) | [@cnakazawa](https://x.com/cnakazawa) |
| Gustavo Madeira Santana | Multi-agents, CLI, web UI | [@gumadeiras](https://github.com/gumadeiras) | [@gumadeiras](https://x.com/gumadeiras) |

---

## Prerequisites

**Required runtime:**

```json
// package.json
"engines": {
  "node": ">=22.12.0"
}
```

**Required package manager:**

```json
"packageManager": "pnpm@10.23.0"
```

Install pnpm:

```bash
corepack enable
corepack prepare pnpm@10.23.0 --activate
```

**Optional native tools** (for Swift/iOS/macOS contributions):

- `swiftlint` and `swiftformat` — Swift code linting/formatting
- `xcodegen` — for iOS/macOS project generation
- Docker or Podman — for Docker-based tests

---

## Repository Layout

```
openclaw/
├── src/                    # Core TypeScript source
│   ├── entry.ts            # CLI entrypoint; respawn logic, profile setup
│   ├── index.ts            # Library entrypoint; exports public API
│   ├── globals.ts          # Verbose/yes flags, themed console helpers
│   ├── logger.ts           # Log helpers (logInfo, logWarn, logError, logDebug)
│   ├── logging.ts          # Barrel: re-exports all logging internals
│   ├── channel-web.ts      # Barrel: re-exports WhatsApp Web channel modules
│   ├── extensionAPI.ts     # Barrel: re-exports extension/agent SDK surface
│   ├── cli/                # Commander program, profile/respawn logic
│   ├── agents/             # Agent scope, identity, workspace, timeouts
│   ├── channels/           # Channel drivers (web/, telegram/, discord/, etc.)
│   ├── config/             # Config loader, session store
│   ├── infra/              # Binaries, dotenv, env, ports, errors, runtime
│   ├── logging/            # Pino-like logger, subsystem logger, console capture
│   ├── process/            # Child-process bridge, exec helpers, RPC
│   ├── gateway/            # Gateway server, protocol, control UI
│   ├── tui/                # Terminal UI
│   └── wizard/             # Onboarding wizard
├── extensions/             # First-party extension packages
├── apps/
│   ├── macos/              # macOS desktop app (Swift)
│   ├── ios/                # iOS app (Swift)
│   └── android/            # Android app (Kotlin/Gradle)
├── ui/                     # Web Control UI (Lit)
├── packages/               # Shared workspace packages
├── skills/                 # Built-in skills
├── test/                   # Test setup, fixtures
├── scripts/                # Build, release, protocol-gen scripts
├── docs/                   # Documentation source (Mintlify)
├── git-hooks/              # Git hooks installed via `prepare`
├── docker-compose.yml      # Compose definition for gateway + CLI services
├── docker-setup.sh         # Interactive Docker setup script (Bash 3.2-compatible)
├── Dockerfile              # Production image
├── vitest.config.ts        # Default test configuration (unit + integration)
├── vitest.unit.config.ts   # Unit-only configuration
├── vitest.e2e.config.ts    # E2E configuration
├── vitest.live.config.ts   # Live (network) test configuration
├── tsconfig.json           # TypeScript base config (legacy decorators)
├── tsdown.config.ts        # Build bundler config (tsdown/rolldown)
├── .oxlintrc.json          # oxlint rules
├── .oxfmtrc.jsonc          # oxfmt formatter config
├── .pre-commit-config.yaml # Pre-commit hook definitions
├── pnpm-workspace.yaml     # Workspace package roots
└── package.json            # Root package; all npm scripts
```

---

## Development Setup

```bash
# 1. Clone
git clone https://github.com/man-oss/openclaw.git
cd openclaw

# 2. Install dependencies (pnpm installs git hooks via `prepare`)
pnpm install

# 3. Copy and configure environment
cp .env.example .env
# Edit .env with your tokens (OPENCLAW_GATEWAY_TOKEN, model API keys, etc.)

# 4. Build the project
pnpm build

# 5. Run locally
pnpm openclaw
# or
pnpm start
```

### Development Mode

```bash
# Run with hot reload (uses scripts/run-node.mjs)
pnpm dev

# Gateway only (skips channel connections)
pnpm gateway:dev

# Gateway with reset
pnpm gateway:dev:reset

# Watch mode for gateway
pnpm gateway:watch

# TUI development
pnpm tui:dev
```

### Environment Variables

The entry point (`src/entry.ts`) reads several control variables:

| Variable | Purpose |
|---|---|
| `OPENCLAW_NO_RESPAWN` | Skip the experimental-warning respawn guard |
| `OPENCLAW_NODE_OPTIONS_READY` | Prevents infinite respawn recursion |
| `OPENCLAW_SKIP_CHANNELS` | Skips channel init (useful in gateway dev mode) |
| `OPENCLAW_PROFILE` | Selects a named CLI profile |
| `NO_COLOR` / `FORCE_COLOR` | Controls terminal color output |

The verbose/yes flags are managed globally in `src/globals.ts`:

```typescript
// src/globals.ts
export function setVerbose(v: boolean)  // enables --verbose console output
export function setYes(v: boolean)      // enables auto-confirm prompts
export function shouldLogVerbose(): boolean
export function logVerbose(message: string)
```

---

## Build System

The build pipeline is driven by `tsdown` (which uses `rolldown` under the hood).

```bash
pnpm build
```

The full build sequence (from `package.json`):

1. `pnpm canvas:a2ui:bundle` — bundles the A2UI canvas module
2. `tsdown` — compiles TypeScript to `dist/`
3. `pnpm build:plugin-sdk:dts` — generates Plugin SDK type declarations (`tsconfig.plugin-sdk.dts.json`)
4. `scripts/canvas-a2ui-copy.ts` — copies canvas assets
5. `scripts/copy-hook-metadata.ts` — writes hook metadata
6. `scripts/write-build-info.ts` — stamps build info
7. `scripts/write-cli-compat.ts` — writes CLI compat info

**Module exports** (`package.json`):

```json
"exports": {
  ".":                          "./dist/index.js",
  "./plugin-sdk":               { "types": "./dist/plugin-sdk/index.d.ts", "default": "./dist/plugin-sdk/index.js" },
  "./plugin-sdk/account-id":   { "types": "./dist/plugin-sdk/account-id.d.ts", "default": "./dist/plugin-sdk/account-id.js" },
  "./cli-entry":                "./openclaw.mjs"
}
```

TypeScript is configured with **legacy decorators** (required by the Control UI):

```json
// tsconfig.json (relevant flags)
"experimentalDecorators": true,
"useDefineForClassFields": false
```

> ⚠️ **Do not flip these flags** unless you are migrating the entire Lit-based Control UI to standard decorators at the same time.

---

## Code Quality — Linting & Formatting

All TypeScript/JavaScript code is linted with **oxlint** and formatted with **oxfmt**.

```bash
# Run all checks (format + type-check + lint)
pnpm check

# Lint only
pnpm lint               # oxlint --type-aware

# Format check only
pnpm format:check       # oxfmt --check

# Apply fixes
pnpm lint:fix           # oxlint --type-aware --fix && pnpm format
pnpm format             # oxfmt --write

# Combined lint + format fix
pnpm lint:fix
```

**Rules file:** `.oxlintrc.json`
**Formatter config:** `.oxfmtrc.jsonc`

### Swift (macOS / iOS)

```bash
pnpm lint:swift         # swiftlint --config .swiftlint.yml
pnpm format:swift       # swiftformat --lint ...
pnpm lint:all           # TypeScript + Swift lint
pnpm format:all         # TypeScript + Swift format
```

Config files: `.swiftlint.yml`, `.swiftformat`

### Docs

```bash
pnpm check:docs         # format check + markdownlint + link audit
pnpm lint:docs:fix      # markdownlint-cli2 --fix
pnpm format:docs        # oxfmt --write on docs/**/*.md
```

Config file: `.markdownlint-cli2.jsonc`

### File Size Limit

```bash
pnpm check:loc          # Enforces max 500 lines per TypeScript file
```

Individual TypeScript source files **must not exceed 500 lines**. Splitting large modules into focused sub-files (see `src/channel-web.ts` for an example of a 900-line file split into barrel exports) is the expected pattern.

---

## Testing

OpenClaw uses [Vitest](https://vitest.dev/) across multiple test suites.

### Running Tests

```bash
# Standard test run (unit + integration, runs in parallel)
pnpm test

# Fast unit-only run
pnpm test:fast          # vitest run --config vitest.unit.config.ts

# Watch mode
pnpm test:watch         # vitest (interactive)

# Coverage report
pnpm test:coverage      # vitest run --config vitest.unit.config.ts --coverage
```

### Test Suites

| Command | Config | Scope |
|---|---|---|
| `pnpm test` | `vitest.config.ts` | Unit + integration (parallel) |
| `pnpm test:fast` | `vitest.unit.config.ts` | Unit only |
| `pnpm test:e2e` | `vitest.e2e.config.ts` | End-to-end |
| `pnpm test:live` | `vitest.live.config.ts` | Live network tests (requires credentials) |
| `pnpm test:docker:all` | Multiple bash scripts | Full Docker suite |

Live tests require: `OPENCLAW_LIVE_TEST=1 CLAWDBOT_LIVE_TEST=1`

### Test Configuration Details

Sourced from `vitest.config.ts`:

```typescript
// Worker count (vitest.config.ts)
const localWorkers = Math.max(4, Math.min(16, os.cpus().length));
const ciWorkers = isWindows ? 2 : 3;

// All tests use process forks for isolation
pool: "forks"

// Environment isolation (critical for env-dependent tests)
unstubEnvs: true,
unstubGlobals: true,

// Test timeout
testTimeout: 120_000,   // 2 minutes
hookTimeout: 120_000,   // (180s on Windows)
```

Test files are discovered from:
- `src/**/*.test.ts`
- `extensions/**/*.test.ts`
- `test/**/*.test.ts`

Setup file: `test/setup.ts`

### Coverage Thresholds

```typescript
// vitest.config.ts
thresholds: {
  lines:      70,
  functions:  70,
  branches:   55,
  statements: 70,
}
```

Coverage is measured on `./src/**/*.ts` only. Large integration surfaces (agents, channels, gateway, TUI, wizard) are explicitly excluded and validated through e2e / manual tests.

### Writing Tests

Follow the patterns established in the codebase:

```typescript
// src/polls.test.ts — unit test pattern
import { describe, expect, it } from "vitest";
import { normalizePollInput } from "./polls.js";

describe("polls", () => {
  it("normalizes question/options and validates maxSelections", () => {
    expect(
      normalizePollInput({ question: "  Lunch? ", options: [" Pizza ", " ", "Sushi"], maxSelections: 2 }),
    ).toEqual({ question: "Lunch?", options: ["Pizza", "Sushi"], maxSelections: 2, ... });
  });
});
```

```typescript
// src/docker-setup.test.ts — integration test pattern with temp sandbox
import { afterAll, beforeAll, describe, expect, it } from "vitest";

describe("docker-setup.sh", () => {
  let sandbox: DockerSetupSandbox | null = null;

  beforeAll(async () => { sandbox = await createDockerSetupSandbox(); });
  afterAll(async () => { await rm(sandbox.rootDir, { recursive: true, force: true }); });

  it("handles env defaults, home-volume mounts, and apt build args", async () => {
    const result = spawnSync("bash", [sandbox.scriptPath], { env: createEnv(sandbox) });
    expect(result.status).toBe(0);
  });
});
```

```typescript
// src/logger.test.ts — vi.fn() mocking pattern
import { afterEach, describe, expect, it, vi } from "vitest";

afterEach(() => {
  resetLogger();
  setLoggerOverride(null);
  setVerbose(false);
});

it("formats messages through runtime log/error", () => {
  const log = vi.fn();
  const runtime: RuntimeEnv = { log, error: vi.fn(), exit: vi.fn() };
  logInfo("info", runtime);
  expect(log).toHaveBeenCalledTimes(1);
});
```

**Key testing rules:**
- Use `afterEach` to reset global state (`setVerbose(false)`, `resetLogger()`, `vi.restoreAllMocks()`)
- Always `vi.stubEnv` / `vi.unstubEnv` for environment variable changes (pool isolation guarantees this is already reset between files)
- Temporary directories must be cleaned up in `afterAll`

---

## Pre-Commit Hooks

Git hooks are installed automatically during `pnpm install` via the `prepare` script:

```bash
# package.json
"prepare": "command -v git >/dev/null 2>&1 && git rev-parse --is-inside-work-tree >/dev/null 2>&1 && git config core.hooksPath git-hooks || exit 0"
```

The project also uses [pre-commit](https://pre-commit.com) (`.pre-commit-config.yaml`) for additional checks. Install it and activate hooks:

```bash
pip install pre-commit
pre-commit install          # or: prek install
```

Run manually against all files:

```bash
pre-commit run --all-files  # or: prek run --all-files
```

### Hooks Summary

| Hook | Tool | Scope |
|---|---|---|
| Trailing whitespace / EOF | pre-commit-hooks | All files (excl. docs/, dist/, vendor/) |
| YAML syntax | pre-commit-hooks | `*.yaml` / `*.yml` |
| Large file guard (500 KB) | pre-commit-hooks | All files |
| Merge conflict markers | pre-commit-hooks | All files |
| Secret detection | detect-secrets v1.5.0 | All files (baseline: `.secrets.baseline`) |
| Shell script linting | shellcheck v0.11.0 | `*.sh` (errors only) |
| GitHub Actions lint | actionlint v1.7.10 | `.github/workflows/**` |
| GitHub Actions security | zizmor v1.22.0 | `.github/workflows/**` |
| TypeScript/JS lint | oxlint --type-aware | `src/`, `test/` |
| TypeScript/JS format | oxfmt --check | `src/`, `test/` |
| Swift lint | swiftlint | `apps/macos/`, `apps/ios/` |
| Swift format | swiftformat --lint | `apps/macos/` |

Shell scripts are checked at `--severity=error` only; warnings are accepted.

---

## Key Architectural Patterns

### Barrel Exports for Large Modules

When a module exceeds ~500 lines, split it into focused sub-files and re-export through a barrel. Example:

```typescript
// src/channel-web.ts — barrel for the WhatsApp Web channel
// Original 900+ line module split into:
export { monitorWebChannel, runWebHeartbeatOnce, ... } from "./web/auto-reply.js";
export { extractText, monitorWebInbox, ...         } from "./web/inbound.js";
export { loginWeb                                  } from "./web/login.js";
export { loadWebMedia, optimizeImageToJpeg         } from "./web/media.js";
export { sendMessageWhatsApp                       } from "./web/outbound.js";
export { createWaSocket, logoutWeb, ...            } from "./web/session.js";
```

### Logging Architecture

Logging is structured through two layers (`src/logging/`):

1. **File logger** — Pino-like, level-filtered, written to daily rolling files in `DEFAULT_LOG_DIR`
2. **Console logger** — captures and routes `console.*` calls with subsystem filtering

```typescript
// src/logger.ts — always use these helpers, not console.log
import { logInfo, logWarn, logError, logSuccess, logDebug } from "./logger.js";

logInfo("subsystem: message");   // auto-routes to subsystem logger if prefix detected
logDebug("detail");              // file-only unless --verbose
logError("failed to connect");   // writes to stderr
```

Subsystem prefix routing (parsed from message format `"subsystem: message"`):

```typescript
// src/logger.ts
const subsystemPrefixRe = /^([a-z][a-z0-9-]{1,20}):\s+(.*)$/i;
```

For tests, override the logger:

```typescript
import { setLoggerOverride, resetLogger } from "./logging.js";

setLoggerOverride({ level: "warn", file: "/tmp/test.log" });
// ... test ...
resetLogger();
```

### Global State

Verbose and yes-mode flags are centralized in `src/globals.ts`:

```typescript
import { setVerbose, isVerbose, setYes, isYes } from "./globals.js";
```

Always reset these in `afterEach` when testing code that reads them.

### CLI Entry and Respawn

`src/entry.ts` implements a self-respawn pattern to inject `--disable-warning=ExperimentalWarning` as a Node CLI flag (not via `NODE_OPTIONS`, which disallows this flag). The guard is bounded by `OPENCLAW_NODE_OPTIONS_READY=1`.

### Control UI Decorators (Lit)

The `ui/` package uses Lit with **legacy decorators**. When adding reactive properties, always use the legacy style:

```typescript
// ✅ Correct — legacy decorator style
@state() foo = "bar";
@property({ type: Number }) count = 0;

// ❌ Wrong — standard accessor fields not supported by current build tooling
accessor foo = "bar";
```

### Docker Scripts

`docker-setup.sh` must remain **Bash 3.2-compatible** (no associative arrays, no `declare -A`). This is enforced by `src/docker-setup.test.ts`:

```typescript
it("avoids associative arrays so the script remains Bash 3.2-compatible", async () => {
  const script = await readFile(join(repoRoot, "docker-setup.sh"), "utf8");
  expect(script).not.toMatch(/^\s*declare -A\b/m);
});
```

---

## Submitting a Pull Request

### What to Do for Different Contribution Types

| Type | Process |
|---|---|
| Bug fix / small improvement | Open a PR directly |
| New feature / architectural change | Start a [GitHub Discussion](https://github.com/openclaw/openclaw/discussions) or ask in Discord first |
| Security vulnerability | See [Security Vulnerabilities](#security-vulnerabilities) — **do not open a public issue** |
| Skill contribution | Submit to [ClawHub](https://clawhub.ai/) |

### PR Checklist

Before opening a PR, verify:

```bash
# Full verification sequence (mirrors CI)
pnpm build && pnpm check && pnpm test
```

- [ ] Tested locally against a running OpenClaw instance
- [ ] `pnpm build` succeeds without errors
- [ ] `pnpm check` passes (format + type-check + lint)
- [ ] `pnpm test` passes
- [ ] CI checks pass on the PR
- [ ] PR is focused — one logical change per PR
- [ ] PR description explains **what** changed and **why**
- [ ] No new files exceed 500 lines (`pnpm check:loc`)
- [ ] Shell scripts pass shellcheck at error severity

### Commit Style

- Use clear, imperative commit messages ("Add X", "Fix Y", "Refactor Z")
- Reference issues where relevant (`Fixes #123`)

---

## AI-Assisted Contributions

AI-generated or AI-assisted PRs are explicitly welcome. Transparency is required:

- [ ] Mark the PR as AI-assisted in the title or description
- [ ] Note the degree of testing: `untested` / `lightly tested` / `fully tested`
- [ ] Include prompts or session logs if possible
- [ ] Confirm you understand what the code does

AI PRs receive the same review as human-written PRs. Reviewers will look more carefully at edge cases and test coverage.

---

## Current Focus Areas

| Area | Description |
|---|---|
| **Stability** | Edge cases in WhatsApp Web and Telegram channel connections |
| **UX** | Onboarding wizard improvements and better error messages |
| **Performance** | Token usage optimization and compaction logic |
| **Skills** | New skills → submit to [ClawHub](https://clawhub.ai/) |

Check [GitHub Issues](https://github.com/openclaw/openclaw/issues) for issues tagged `good first issue`.

---

## Security Vulnerabilities

Report vulnerabilities directly to the repository owning the affected component. **Do not open public GitHub issues for security findings.**

| Component | Report to |
|---|---|
| Core CLI and gateway | [openclaw/openclaw](https://github.com/openclaw/openclaw) |
| macOS desktop app (`apps/macos`) | [openclaw/openclaw](https://github.com/openclaw/openclaw) |
| iOS app (`apps/ios`) | [openclaw/openclaw](https://github.com/openclaw/openclaw) |
| Android app (`apps/android`) | [openclaw/openclaw](https://github.com/openclaw/openclaw) |
| ClawHub | [openclaw/clawhub](https://github.com/openclaw/clawhub) |
| Trust and threat model | [openclaw/trust](https://github.com/openclaw/trust) |
| Unsure / cross-cutting | **security@openclaw.ai** |

### Required in Every Security Report

1. **Title** — concise description
2. **Severity Assessment** — CVSS or qualitative (Critical/High/Medium/Low)
3. **Impact** — what an attacker can achieve
4. **Affected Component** — file path(s), function name(s), version(s)
5. **Technical Reproduction** — step-by-step repro or proof-of-concept code
6. **Demonstrated Impact** — evidence that the impact is real and exploitable
7. **Environment** — OS, Node version, OpenClaw version
8. **Remediation Advice** — proposed fix or mitigation

Reports lacking reproduction steps, demonstrated impact, or remediation advice will be deprioritized. AI-generated scanner findings without researcher validation will be treated as low priority.