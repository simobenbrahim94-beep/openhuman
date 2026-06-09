# OpenHuman

**AI assistant for communities — React + Tauri v2 desktop app with a Rust core (JSON-RPC / CLI) embedded in-process.**

Architecture docs: [`gitbooks/developing/architecture.md`](gitbooks/developing/architecture.md) | [Frontend](gitbooks/developing/architecture/frontend.md) | [Tauri shell](gitbooks/developing/architecture/tauri-shell.md) | [Agent harness](gitbooks/developing/architecture/agent-harness.md)

Also read: **[`.claude/memory.md`](.claude/memory.md)** — fixes, gotchas, strict rules, workflow notes accumulated from past sessions.

---

## Repository layout

| Path                        | Role                                                                                                                           |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **`app/`**                  | pnpm workspace `openhuman-app`: Vite + React (`app/src/`), Tauri desktop host (`app/src-tauri/`), Vitest tests                 |
| **`src/`** (root)           | Rust lib crate `openhuman` + `openhuman-core` CLI binary (`src/main.rs`) — `src/core/` (transport), `src/openhuman/*` domains  |
| **`Cargo.toml`** (root)     | Core crate; `cargo build --bin openhuman-core`. Also `slack-backfill` and `gmail-backfill-3d` in `src/bin/`.                   |
| **`tests/`**                | Rust integration tests (`json_rpc_e2e.rs` and 130+ test files covering all domains).                                          |
| **`packages/`**             | Distribution: `arch/`, `deb/`, `homebrew/`, `npm/` (pre-built binary downloader), `tauri-plugin-ptt/` (PTT plugin).           |
| **`scripts/`**              | Dev utilities: `debug/` runner harness, `agent-batch/`, mock API scripts, CI helpers, release scripts.                        |
| **`e2e/`**                  | Docker-based E2E environment (Dockerfile, docker-compose.yml, entrypoint scripts).                                             |
| **`remotion/`**             | Video rendering for mascot runtime assets (`remotion.config.ts`, `src/`).                                                     |
| **`gitbooks/developing/`**  | 37 contributor docs: architecture, testing strategy, CEF, MCP server, integrations, release policy.                           |
| **`docs/`**                 | Deep internals. Public contributor docs in `gitbooks/developing/`.                                                             |
| **`workflow/`**             | 5 Markdown files (`00`–`05`) defining the full PR workflow: plan → implement → verify → checks → commit.                      |

Commands assume **repo root**. Root `package.json` is `openhuman-repo` (private, pnpm-enforced).

---

## Runtime scope

- **Shipped product**: desktop — Windows, macOS, Linux. No Android/iOS in the Tauri host.
- **Core runs in-process** as a tokio task (sidecar removed PR #1061). Lifecycle: `core_process::CoreProcessHandle` in `app/src-tauri/src/core_process.rs`. Frontend RPC → `http://127.0.0.1:<port>/rpc` with per-launch hex bearer handed in-memory via `run_server_embedded_with_ready(rpc_token: Some(_))`. Renderer reads bearer via `core_rpc_token` Tauri command. `OPENHUMAN_CORE_TOKEN` still honoured for CLI/docker/cloud. Set `OPENHUMAN_CORE_REUSE_EXISTING=1` for external core debugging.
- **Default port**: `7788`. Falls back to `7789–7798` if busy (`pick_listen_port` in `src/openhuman/connectivity/rpc.rs`).

**Where logic lives:**

- **Rust core** (`src/`): business logic, execution, domains, RPC, persistence, CLI. Authoritative.
- **Tauri + React** (`app/`): UX, screens, navigation, bridging. Presents and orchestrates only.

---

## iOS client (experimental, non-shipping)

Connects to desktop core via `ConnectionProfile` transport strategies in `app/src/services/transport/`: `LanHttpTransport`, `TunnelTransport` (E2E encrypted XChaCha20-Poly1305), `CloudHttpTransport`. Key paths: PTT plugin `packages/tauri-plugin-ptt/`, iOS screens `app/src/pages/ios/`, devices domain `src/openhuman/devices/`, tunnel crypto `app/src/lib/tunnel/`. Build: `pnpm tauri:ios:dev` (stock `@tauri-apps/cli`, not vendored CEF). Backend dep: `tinyhumansai/backend#709`.

---

## Commands (from repo root)

```bash
pnpm dev                  # Vite dev server only
pnpm dev:app              # Full Tauri desktop dev (CEF, loads env via scripts/load-dotenv.sh)
pnpm dev:staging          # Staging env desktop dev
pnpm build                # Production UI build
pnpm typecheck            # tsc --noEmit (alias: compile)
pnpm lint                 # ESLint --cache
pnpm format               # Prettier write + cargo fmt
pnpm format:check         # Prettier check + cargo fmt --check
pnpm i18n:check           # Enforce locale key parity (CI gate)
pnpm i18n:english:check   # Detect English placeholders in non-en locales (pre-failing on main: ~1312 hits)
pnpm knip                 # Unused dependency detection

# Rust
cargo check --manifest-path Cargo.toml
cargo build --manifest-path Cargo.toml --bin openhuman-core
cargo check --manifest-path app/src-tauri/Cargo.toml   # or: pnpm rust:check
cargo fmt --all                                         # Always run after any Rust generation

# macOS Apple Silicon workaround (whisper-rs / llama.cpp)
GGML_NATIVE=OFF cargo check --manifest-path Cargo.toml
```

`pnpm core:stage` is a no-op (sidecar removed).

**Tests**: `pnpm test` (Vitest) · `pnpm test:coverage` · `pnpm test:rust` (`scripts/test-rust-with-mock.sh`).
**Quality**: ESLint + Prettier + Husky. Pre-push hook runs `pnpm rust:check`.

### Agent debug runners (`scripts/debug/`)

Summary-sized stdout; full output teed to `target/debug-logs/`. Add `--verbose` to stream raw.

```bash
pnpm debug unit                                    # full Vitest suite
pnpm debug unit src/components/Foo.test.tsx        # one file (path relative to app/src/)
pnpm debug unit -t "renders empty state"           # filter by name
pnpm debug e2e test/e2e/specs/smoke.spec.ts        # WDIO E2E
pnpm debug rust                                    # cargo tests
pnpm debug rust json_rpc_e2e                       # targeted
pnpm debug logs                                    # list recent
pnpm debug logs last                               # print most recent
```

> **`pnpm debug unit` path is relative to `app/src/`** — pass `providers/__tests__/Foo.test.tsx`, not the full `app/src/...` path.

### Coverage requirement (merge gate)

PRs need **≥ 80% coverage on changed lines** via `diff-cover` over Vitest + `cargo-llvm-cov` lcov. Enforced by `.github/workflows/coverage.yml`.

---

## Rust toolchain

Pinned in `rust-toolchain.toml`:

```toml
[toolchain]
channel = "1.93.0"   # pinned below 1.94 — matrix-sdk recursion limit overflow
components = ["rustfmt", "clippy"]
profile = "minimal"
```

---

## Configuration

- **[`.env.example`](.env.example)** — Rust core, Tauri shell, backend URL, logging (~369 vars). Load: `source scripts/load-dotenv.sh`.
- **[`app/.env.example`](app/.env.example)** — `VITE_*` vars (~105 vars). Copy to `app/.env.local`.
- **Frontend config** centralized in [`app/src/utils/config.ts`](app/src/utils/config.ts) — never read `import.meta.env` directly elsewhere.
- **Rust config**: TOML `Config` struct (`src/openhuman/config/schema/types.rs`) with env overrides (`load.rs`).

### Key environment variables

| Var | Purpose |
| --- | ------- |
| `OPENHUMAN_ACTION_DIR` | Agent read/write root (default `~/OpenHuman/projects`) |
| `OPENHUMAN_CORE_TOKEN` | Per-launch auth bearer (in-process) or manual token (CLI/docker) |
| `OPENHUMAN_CORE_REUSE_EXISTING=1` | Attach to externally-started core for debugging |
| `OPENHUMAN_APPROVAL_GATE=0` | Disable the approval gate |
| `OPENHUMAN_APP_ENV` | `staging` or `production` |
| `OPENHUMAN_LOCAL_AI_TIER` | Override local AI model tier at config load time |
| `OPENHUMAN_MODEL` | Override default LLM model |
| `GGML_NATIVE=OFF` | Workaround for whisper-rs / llama.cpp on macOS Tahoe Apple Silicon |
| `OPENHUMAN_SERVICE_MOCK` | Enable mock backend for testing |

### Config system (Rust)

- **Corruption recovery**: `parse_config_with_recovery` → try primary → try `.bak` → archive corrupt → `Config::default()`. App always starts.
- **New fields** must use `#[serde(default = "fn_name")]` (not bare `#[serde(default)]` — that gives `0`/`false` instead of domain defaults).
- **`.bak`** is permanent; reflects the last-known-good config before the most recent write.

### Agent access & security

The `[autonomy]` block (`src/openhuman/config/schema/autonomy.rs`) drives `SecurityPolicy` (`src/openhuman/security/policy.rs`). Tiers: `readonly` / `supervised` / `full` × `workspace_only` × `trusted_roots` × `allow_tool_install`. Edit via `config.update_autonomy_settings` RPC or Settings → Agent access.

**Two path roots** (`src/openhuman/config/schema/types.rs`):

- **`action_dir`** — agent's read/write root. Acting tools resolve relative paths here. Default: `~/OpenHuman/projects` (`OPENHUMAN_ACTION_DIR`).
- **`workspace_dir`** — internal state (`~/.openhuman/users/<id>/workspace`). Agent tools **cannot** write here — enforced by `is_workspace_internal_path` fail-closed regardless of tier/trusted_roots.

**Command permission model**: `classify_command` → `CommandClass` (`Read`/`Write`/`Network`/`Install`/`Destructive`); unrecognized = `Write`. `gate_decision(class, tier)` → `Allow`/`Prompt`/`Block`. System/credential dirs unconditionally blocked (`is_always_forbidden`).

**Path validation entry point**: `src/openhuman/security/policy.rs` — `validate_path` / `validate_parent_path`. All file I/O must go through this API. Call `validate_parent_path` **before** `create_dir_all` — calling it after allows symlink attacks to create directories outside the workspace before the check fires (issue #1927).

**Approval gate** ON by default (opt out: `OPENHUMAN_APPROVAL_GATE=0`). Parks interactive chat turns only; background/cron allowed through. Frontend surfaces via `ApprovalRequestCard`. 10-min TTL → Deny.

**Sandbox backends** (opt-in per agent via `sandbox_mode = "sandboxed"`): Docker (remote/cron), Local OS jail (Landlock/Seatbelt/AppContainer, desktop), Noop fallback. In-Rust path hardening applies regardless.

---

## Testing

### Unit (Vitest)

- Co-locate as `*.test.ts(x)` under `app/src/**`. Config: `app/test/vitest.config.ts`.
- Run: `pnpm test` or `pnpm test:coverage`. Prefer behavior over implementation. No real network, no time flakes.
- **Bare `vitest run <path>` fails** — must use `--config test/vitest.config.ts` or `pnpm debug unit`.

### Shared mock backend

- Core: `scripts/mock-api-core.mjs` · Server: `scripts/mock-api-server.mjs` · E2E: `app/test/e2e/mock-server.ts`.
- Admin: `GET /__admin/health`, `POST /__admin/reset`, `POST /__admin/behavior`, `GET /__admin/requests`.
- Manual: `pnpm mock:api`.

### E2E (WDIO — dual platform)

Full guide: [`gitbooks/developing/e2e-testing.md`](gitbooks/developing/e2e-testing.md).

- **Linux (CI)**: `tauri-driver` (WebDriver :4444). **macOS (local)**: Appium Mac2 (XCUITest :4723).
- Specs: `app/test/e2e/specs/*.spec.ts`. Use `element-helpers.ts` helpers, never raw `XCUIElementType*`.
- `e2e-run-spec.sh` creates/cleans temp `OPENHUMAN_WORKSPACE` by default.

### Rust tests

```bash
pnpm test:rust
bash scripts/test-rust-with-mock.sh --test json_rpc_e2e
cargo test -p openhuman --lib -- "artifacts"      # lib crate tests (--lib required)
cargo test -p openhuman -- "security::policy"     # security policy tests
cargo test -p openhuman -- "memory::tree"         # memory tree tests
cargo test -p openhuman -- config::schema::load::tests
```

**Key patterns:**
- `cargo test -p openhuman --lib` is required for lib crate tests (not `-p openhuman` alone).
- Global static cache tests need a reset guard: `struct CacheResetGuard; impl Drop for CacheResetGuard { fn drop(&mut self) { *CACHE.lock() = None; } }`.
- All new SQLite connections must call `conn.busy_timeout(Duration::from_secs(15))` immediately after `Connection::open()`.
- `cargo fmt --all` is required after any Rust code generation — CI rejects unformatted output.

---

## Frontend (`app/src/`)

**Provider chain** (`App.tsx`): `Sentry.ErrorBoundary` → `Redux Provider` → `PersistGate` → `BootCheckGate` → `CoreStateProvider` → `SocketProvider` → `ChatRuntimeProvider` → `HashRouter` → `CommandProvider` → `ServiceBlockingGate` → `AppShell`.

No `UserProvider`/`AIProvider`/`SkillProvider` — auth lives in `CoreStateProvider` via `fetchCoreAppSnapshot()` RPC.

**State** (`store/`): Redux Toolkit slices — `accounts`, `agentProfile`, `channelConnections`, `chatRuntime`, `companion`, `connectivity`, `coreMode`, `deepLinkAuth`, `locale`, `mascot`, `notification`, `persona`, `providerSurface`, `ptt`, `rewards`, `socket`, `theme`, `thread`. Prefer Redux over ad-hoc `localStorage`.

**Services** (`services/`): `apiClient`, `socketService`, `coreRpcClient`, `coreCommandClient`, `chatService`, `analytics`, `notificationService`, `webviewAccountService`, `daemonHealthService`, `artifactDownloadService`, `bootCheckService`, `coreHealthMonitor`, `coreProcessControl`, `meetCallService`, `memorySourcesService`, `pttService`, `walletApi`, plus domain `api/*` clients. Always use `invoke('core_rpc_relay', ...)` for core RPC.

**Routing** (`AppRoutes.tsx`, HashRouter): `/` (Welcome), `/onboarding/*`, `/home`, `/human`, `/intelligence`, `/skills`, `/chat`, `/channels`, `/invites`, `/notifications`, `/rewards`, `/settings/*`. No `/login`, `/mnemonic`, `/agents`, `/conversations`.

> **Settings is a full route, not a modal** — `/settings/*` uses nested `<Routes>` in `Settings.tsx`. A `<Route path="*">` catch-all redirects unmatched sub-paths to `/settings`.

**AI config**: bundled prompts in `src/openhuman/agent/prompts/` (also via `tauri.conf.json` resources). Loaders in `app/src/lib/ai/` with `?raw` imports.

**Navigation**: `BottomTabBar.tsx` is the active nav component (Home, Chat, Skills, Intelligence, Automation, Notifications). `MiniSidebar.tsx` is retained but inactive.

### Key frontend gotchas

- **CORS on startup** — `ServiceBlockingGate` must use `invoke('core_rpc_relay')`, not raw `fetch()` / `callCoreRpc()`. Socket isn't connected at fresh launch (no token), causing CORS preflight failures.
- **`CoreStateProvider` blast radius** — consumed by ~25 components; treat it as high-risk. Bootstrap retries up to 5 attempts (~15s) before giving up. Keep `isBootstrapping: true` on initial failure; do not set `false` prematurely.
- **Auth tokens not in Redux persist** — They live in the Rust core, fetched via `fetchCoreAppSnapshot()` RPC. `PersistGate` only gates non-auth state.
- **Analytics triple gate** — `isAnalyticsEnabled()` AND `GA_MEASUREMENT_ID` present AND `!IS_DEV`. All three must pass; go through `app/src/services/analytics.ts`, never call `ReactGA` directly. Route tracking via `useLocation()` effect in `AppShell`.

---

## Tauri shell (`app/src-tauri/`)

Thin desktop host. Key modules: `core_process`, `core_rpc`, `cdp`, `cef_preflight`, `cef_profile`, `dictation_hotkeys`, `file_logging`, `mascot_native_window`, `screen_capture`, `window_state`, `native_notifications`, `notification_settings`, `local_data_reset`, `ptt_overlay`, per-provider scanners (`discord_scanner`, `gmessages_scanner`, `imessage_scanner`, `slack_scanner`, `telegram_scanner`, `wechat_scanner`, `whatsapp_scanner`, `meet_scanner`), `meet_audio`/`meet_call`/`meet_video`, `fake_camera`, `webview_accounts`, `webview_apis`.

Additional IPC modules: `artifact_commands`, `companion_commands`, `deep_link_ipc_windows` (named pipe, 40 retries × 50ms), `mcp_commands`, `notch_window`, `process_kill`, `reset_reboot_schedule`.

IPC commands: `greet`, `write_ai_config_file`, `ai_get_config`, `ai_refresh_config`, `core_rpc_relay`, `core_rpc_token`, `start_core_process`, `restart_core_process`, `recover_port_conflict`, window commands, `openhuman_*` daemon helpers.

> **New Tauri command requires a `permissions/` TOML entry** — `app/src-tauri/build.rs` must include `println!("cargo:rerun-if-changed=permissions")` and `println!("cargo:rerun-if-changed=capabilities")` or ACL tables go stale and commands silently fail at runtime (issue #270).

### Mascot native window

The floating mascot is a native `NSPanel` + `WKWebView` in `mascot_native_window.rs` — not a Tauri window. Communication uses `evaluateJavaScript` to dispatch `CustomEvent` on `window`. **Not** subject to the CEF JS injection ban.

### CEF child webviews — no new JS injection

Embedded provider webviews **must not** grow new JS injection. No new `.js` under `webview_accounts/`, no new `build_init_script`/`RUNTIME_JS` blocks, no CDP `Page.addScriptToEvaluateOnNewDocument`. New behavior lives in CEF handlers, CDP from scanner modules, or Rust-side IPC hooks. Legacy injection (gmail, linkedin, google-meet) is grandfathered but should shrink. Audit new Tauri plugins for `js_init_script` calls.

---

## Rust core (`src/`)

### Domain layout (`src/openhuman/`)

Full domain list (100+ directories):

`about_app`, `accessibility`, `agent`, `agent_experience`, `agent_meetings`, `agent_memory`, `agent_orchestration`, `agent_registry`, `agent_tool_policy`, `app_state`, `approval`, `artifacts`, `audio_toolkit`, `autocomplete`, `billing`, `channels`, `codegraph`, `composio`, `config`, `connectivity`, `context`, `cost`, `council_registry`, `credentials`, `cron`, `cwd_jail`, `dashboard`, `desktop_companion`, `devices`, `doctor`, `embeddings`, `encryption`, `file_state`, `health`, `heartbeat`, `http_host`, `image`, `inference`, `integrations`, `javascript`, `keyring`, `keyring_consent`, `learning`, `mcp_audit`, `mcp_client`, `mcp_registry`, `mcp_server`, `meet`, `meet_agent`, `memory`, `memory_archivist`, `memory_conversations`, `memory_diff`, `memory_entities`, `memory_graph`, `memory_queue`, `memory_search`, `memory_sources`, `memory_store`, `memory_sync`, `memory_tools`, `memory_tree`, `migration`, `migrations`, `model_council`, `monitor`, `notifications`, `overlay`, `people`, `prompt_injection`, `provider_surfaces`, `redirect_links`, `referral`, `routing`, `runtime_node`, `runtime_python`, `sandbox`, `scheduler_gate`, `screen_intelligence`, `search`, `security`, `service`, `session_db`, `skill_registry`, `skill_runtime`, `socket`, `startup`, `subconscious`, `task_sources`, `team`, `test_support`, `text_input`, `threads`, `tls`, `todos`, `tokenjuice`, `tool_registry`, `tool_timeout`, `tools`, `update`, `voice`, `wallet`, `web3`, `webhooks`, `webview_accounts`, `webview_apis`, `webview_notifications`, `whatsapp_data`, `workflows`, `workspace`, `x402`.

**Skills runtime rebuilt** (PR #2707): QuickJS is gone; skills now run as orchestrator-focused agents via `skills_run` RPC. Default skills live in `src/openhuman/skills/defaults/<id>/` with `skill.toml` + `SKILL.md`, registered in `registry.rs` `DEFAULT_SKILLS` const. Seeded into `<workspace>/skills/` on boot (idempotent). Bundled defaults: `github-issue-crusher`, `dev-workflow`. Skills run with 200-iteration cap and full web access.

**Codegraph tools** (PR #2707): `codegraph_index` and `codegraph_search` registered in `src/openhuman/tools/ops.rs`. Implementation in `src/openhuman/codegraph/` — tree-sitter extraction, SQLite FTS5, dense embeddings, RRF fusion. Auto-indexes on first search.

**Tool names are exact** — always verify in `src/openhuman/tools/ops.rs`. Key: `edit` (not `edit_file`), `composio` (not `composio_execute`), `codegraph_index`, `codegraph_search`.

**`cron_add` RPC**: was missing from `schemas.rs` (only existed as an agent tool). Now exposed as `openhuman.cron_add`. Frontend wrapper: `openhumanCronAdd()` in `app/src/utils/tauriCommands/cron.ts`.

**Rules:**

- New functionality → dedicated subdirectory (`openhuman/<domain>/mod.rs` + siblings). No new root-level `*.rs` files.
- **Tool ownership**: domain tools live in that domain's `tools.rs`, re-exported via `src/openhuman/tools/mod.rs`. Only cross-cutting families stay in `tools/impl/`.
- **Memory source identity**: per-item IDs are dedupe keys only; set `metadata.path_scope` to stable collection scope.
- **Controller-only exposure**: use the registry, not branches in `cli.rs`/`jsonrpc.rs`.

### Canonical module shape

| File         | When                         | Role                                                                                          |
| ------------ | ---------------------------- | --------------------------------------------------------------------------------------------- |
| `mod.rs`     | always                       | Export-focused only: `mod`/`pub mod` + `pub use` + controller schema pair. No business logic. |
| `types.rs`   | domain has types             | Serde domain types.                                                                           |
| `store.rs`   | domain persists              | Persistence layer.                                                                            |
| `ops.rs`     | domain has logic             | Business logic + handlers returning `RpcOutcome<T>`.                                          |
| `schemas.rs` | RPC-facing                   | Controller schemas + `handle_*` fns delegating to `ops.rs`.                                   |
| `tools.rs`   | domain owns agent tools      | Tool implementations.                                                                         |
| `bus.rs`     | domain has event subscribers | `EventHandler` impls.                                                                         |
| tests        | new/changed behavior         | Inline `#[cfg(test)] mod tests` or sibling `*_tests.rs`.                                      |

### Controller migration checklist

1. `mod.rs`: add `mod schemas;`, re-export `all_controller_schemas`/`all_registered_controllers`.
2. `schemas.rs`: define schemas, handlers delegating to `ops.rs`.
3. Wire into `src/core/all.rs`. Remove from `src/core/dispatch.rs`.

### `src/core/` — transport only

Modules: `all`, `auth`, `cli`, `dispatch`, `event_bus/`, `jsonrpc`, `logging`, `observability`, `types`, etc. No business logic here.

### Event bus (`src/core/event_bus/`)

Typed pub/sub + native request/response. Both singletons — use module-level functions.

- **Broadcast** (`publish_global`/`subscribe_global`): fire-and-forget, many subscribers.
- **Native request/response** (`register_native_global`/`request_native_global`): one-to-one typed dispatch, zero serialization, internal-only.

Core types: `DomainEvent` (events.rs), `EventBus` (bus.rs), `NativeRegistry` (native_request.rs), `EventHandler`/`SubscriptionHandle` (subscriber.rs).

Domains: `agent`, `memory`, `channel`, `cron`, `skill`, `tool`, `webhook`, `system`.

Each domain owns `bus.rs` with handlers. Convention: `<Purpose>Subscriber`, `name()` → `"<domain>::<purpose>"`.

**Adding events:** add to `DomainEvent`, extend `domain()` match, create `<domain>/bus.rs`, register at startup, publish via `publish_global`.

**Adding native handlers:** define req/resp types (`Send + 'static`, not `Serialize`), register at startup keyed by `"<domain>.<verb>"`, dispatch via `request_native_global`.

### Key Rust utilities

- **`src/openhuman/util.rs`**: `ceil_char_boundary` — safe string slicing; always use instead of raw byte-index slicing to avoid UTF-8 panics.
- **`sandbox_mode = "read_only"` in agent.toml is metadata only** — never enforced at runtime. Actual security from `config.autonomy`.
- **`max_iterations` hard-fails** — hits `anyhow::bail!` in `tool_loop.rs:705`; there is no graceful truncation. Budget iterations carefully.

---

## MCP infrastructure

- **`mcp_registry`** — registry of available MCP servers.
- **`mcp_client`** — MCP client implementation.
- **`mcp_server`** — MCP server implementation (exposes OpenHuman tools over MCP protocol).
- **`mcp_audit`** — audit logging for MCP calls.
- Frontend MCP config: `app/src/lib/mcp/`. Tauri IPC commands in `app/src-tauri/src/mcp_commands.rs`.

---

## Design & patterns

**Visual**: ocean primary `#4A83DD` (legacy) / primary blue `#2F6EF4` (light theme, April 2026 redesign). Sage/amber/coral semantics. Inter + Cabinet Grotesk + JetBrains Mono. Design tokens in [`app/tailwind.config.js`](app/tailwind.config.js). Figma source: `OpenHuman-Prod` node `2094-250136`.

**Light theme (April 2026)**: full dark-to-light redesign shipped. All pages converted from dark glass-morphism to light theme. `BottomTabBar.tsx` is active nav; `MiniSidebar.tsx` retained as backup.

**Key rules:**

- File size: prefer ≤ ~500 lines.
- **No dynamic imports** in production `app/src` — static `import`/`import type` only. Guard heavy paths with try/catch. Exceptions: test files, `.d.ts`, config files.
- **i18n**: all UI text through `useT()` from `app/src/lib/i18n/I18nContext`. Add key to `en.ts` **and real translations to all locale files** (`ar`, `bn`, `de`, `es`, `fr`, `hi`, `id`, `it`, `ko`, `pl`, `pt`, `ru`, `zh-CN`). CI enforces parity (`pnpm i18n:check`) and detects English placeholders (`pnpm i18n:english:check`). Locale files are single flat files at `app/src/lib/i18n/<locale>.ts` — no chunks layout.
- **Dual socket sync**: keep `socketService`/MCP transport aligned with core socket behavior.
- **Tauri guard**: use `isTauri()` or wrap `invoke(...)` in try/catch — never check `window.__TAURI__` directly.
- **Standard settings padding**: all settings panel content areas use `p-4 space-y-4`.

---

## Debug logging (must follow)

- Default to **verbose diagnostics** on new/changed flows.
- Log entry/exit, branches, external calls, retries/timeouts, state transitions, errors.
- Stable grep-friendly prefixes (`[domain]`, `[rpc]`), correlation fields (request IDs, method names).
- Rust: `log`/`tracing` at `debug`/`trace`. App: namespaced `debug`.
- **Never** log secrets or full PII.
- Changes lacking logging are incomplete.

---

## Feature design workflow

Specify → prove in Rust → prove over RPC → surface in UI → test.

1. **Specify** — ground in existing domains, controller patterns, JSON-RPC naming (`openhuman.<namespace>_<function>`).
2. **Implement in Rust** — domain logic + unit tests.
3. **JSON-RPC E2E** — extend `tests/json_rpc_e2e.rs` / `scripts/test-rust-with-mock.sh`.
4. **UI** — React + `core_rpc_relay`/`coreRpcClient`. Keep rules in core.
5. **App unit tests** — Vitest.
6. **App E2E** — desktop specs.

Update `src/openhuman/about_app/` when adding/removing/renaming user-facing features. Define E2E scenarios up front covering happy paths, failures, auth gates.

---

## Git workflow

Contribute via your fork. Recommended remotes:

```text
origin    git@github.com:<your-username>/openhuman.git  (push here)
upstream  git@github.com:tinyhumansai/openhuman.git     (fetch-only)
```

- **Never write code on `main`.** Branch off `upstream/main` for all work.
- Issues and PRs on upstream `tinyhumansai/openhuman`.
- Push to `origin` (fork), never `upstream`. PRs with `--head <your-username>:<branch>`.
- Use issue/PR templates verbatim.
- On push blockers: fix your own hook failures; bypass with `--no-verify` only for unrelated pre-existing breakage (call out in PR body).
- **Stage specific files** — never `git add -A`; always `git add <specific-files>`.
- **`tauri-cef` and `tauri-plugin-notification` are git submodules** — fix with `git submodule update --remote --checkout` when upstream updates them.

### PR checklist CI

`scripts/check-pr-checklist.mjs` requires `- [x] N/A: <reason>` for N/A items. `- [ ] N/A:` (unchecked) fails the check even with "N/A:" text.

---

## Platform notes

- **Vendored CEF-aware `tauri-cli`**: only the vendored CLI at `app/src-tauri/vendor/tauri-cef/crates/tauri-cli` bundles Chromium correctly. Stock `@tauri-apps/cli` produces broken bundles. Reinstall: `cargo install --locked --path app/src-tauri/vendor/tauri-cef/crates/tauri-cli`.
- **macOS deep links**: require built `.app` bundle (`pnpm tauri build --debug --bundles app`), not `tauri dev`.
- **Windows deep links**: `openhuman://` registered via `tauri-plugin-deep-link::register_all`. Named-pipe IPC in `deep_link_ipc_windows.rs` forwards URL to primary process; loopback OAuth server at `127.0.0.1:53824` (RFC 8252) is the preferred path.
- **Core standalone debugging**: `./target/debug/openhuman-core serve` (token at `{workspace}/core.token`). Public endpoints: `GET /health`, `GET /schema`, `GET /events`.
- **macOS Tahoe + whisper-rs / llama.cpp**: `cargo build` fails on Apple Silicon because `GGML_NATIVE=ON` + Apple clang 21+ refuse `-mcpu=native` with `--target=arm64-apple-macosx`. Workaround: `GGML_NATIVE=OFF cargo check`. Patch `~/.cargo/registry/.../whisper-rs-sys-*/build.rs` for full builds (fragile — resets on `cargo clean`).
- **Cargo incremental builds can serve stale UI** — run `cargo clean --manifest-path app/src-tauri/Cargo.toml` if the app shows old frontend after a Rust rebuild.
- **Worktree `pnpm build` rolldown fix** — worktrees can miss `@rolldown/binding-darwin-arm64`; fix with `pnpm install --force`.

### Docker / cloud deployment

`docker-compose.yml` at repo root: `openhuman-core` service, port `${OPENHUMAN_CORE_PORT:-7788}:7788`, read-only filesystem, no new privileges, `cap_drop: ALL`, `mem_limit: ${OPENHUMAN_CORE_MEM_LIMIT:-4g}`, `cpus: ${OPENHUMAN_CORE_CPUS:-2.0}`, healthcheck `GET http://localhost:7788/health` every 30s.

---

## Pre-existing issues (do not attempt to fix unless tasked)

- **`composio::action_tool` tests** — intermittently flaky in full suite (shared global state); passes in isolation.
- **Upstream `main` Vitest/TS failures** — missing iOS experimental deps (`@noble/ciphers/chacha`, `qrcode.react`, `@tauri-apps/plugin-barcode-scanner`). Verify on base branch before blaming your PR.
- **`pnpm i18n:english:check`** — exits with ~1312 unexpected-English hits on a clean checkout; treat as advisory, not a hard block.
- **`cargo check` / `cargo test` on macOS Tahoe** — llama.cpp cmake failure; pre-existing on `main`.

---

## Coding philosophy

- **Unix-style modules**: small, single-responsibility, composed through clear boundaries.
- **Tests before the next layer**: untested code is incomplete.
- **Docs with code**: update AGENTS.md or architecture docs when rules or behavior change.
