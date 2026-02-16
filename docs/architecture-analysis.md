# ZeroClaw Technical Architecture Analysis

## Executive Summary

ZeroClaw is a Rust-native autonomous AI agent runtime designed for extreme efficiency: a ~3.4MB binary with <5MB RAM footprint and <10ms startup time. The architecture is **trait-driven and modular**, where every major subsystem is defined as a Rust trait. This allows any component (providers, channels, tools, memory, observability, runtime, tunnels) to be swapped via configuration without code changes.

The system ships as a single statically-linked binary with a CLI entrypoint (`clap`-based), an HTTP gateway (axum), a daemon supervisor, and support for 22+ LLM providers, 9+ messaging channels, and a full-stack hybrid search memory engine built on SQLite.

---

## 1. High-Level Architecture

```
                     CLI (clap)
                        |
          +-------------+-------------+
          |             |             |
       Agent        Gateway        Daemon
     (chat loop)   (HTTP/axum)   (supervisor)
          |             |             |
          +------+------+------+------+
                 |             |
           +-----+-----+ +----+----+
           | Provider   | | Channel |
           | (trait)    | | (trait) |
           +-----+-----+ +----+----+
                 |             |
           +-----+-----+ +----+----+
           | Memory     | | Tools   |
           | (trait)    | | (trait) |
           +-----+-----+ +----+----+
                 |             |
           +-----+-----+ +----+----+
           | Security   | | Runtime |
           | Policy     | | Adapter |
           +-----------+ +----+----+
                              |
                        +-----+-----+
                        |Observability|
                        |  (trait)   |
                        +-----------+
```

### Core Design Principles

| Principle | Implementation |
|-----------|---------------|
| **Trait-driven modularity** | 8+ core traits (`Provider`, `Channel`, `Tool`, `Memory`, `Observer`, `RuntimeAdapter`, `Tunnel`, `Identity`) define all extension points |
| **Zero overhead** | Release profile uses `opt-level = "z"`, LTO, single codegen unit, panic=abort, symbol stripping |
| **Secure by default** | Deny-by-default allowlists, workspace scoping, pairing-gated gateway, encrypted secrets, rate limiting |
| **Single binary** | All features compiled into one ~3.4MB statically-linked executable |
| **No external services** | Memory/search engine is fully embedded (SQLite + FTS5 + cosine vector search) |

---

## 2. Module Map

### 2.1 Source Tree Overview

```
src/
  main.rs           -- CLI entrypoint, command routing (clap derive)
  lib.rs            -- Public module exports, shared command enums
  identity.rs       -- AIEOS v1.1 + OpenClaw identity parsing
  migration.rs      -- OpenClaw data migration
  util.rs           -- Shared utilities (truncation, etc.)

  agent/            -- Orchestration loop
    mod.rs, loop_.rs  -- Agent turn execution, tool-call parsing, history management

  providers/        -- LLM provider implementations
    traits.rs       -- Provider trait, ChatMessage, ChatResponse, ToolCall
    openrouter.rs   -- OpenRouter (primary)
    anthropic.rs    -- Anthropic (Claude)
    openai.rs       -- OpenAI
    ollama.rs       -- Ollama (local)
    gemini.rs       -- Google Gemini
    compatible.rs   -- Generic OpenAI-compatible adapter (used by 15+ providers)
    reliable.rs     -- Retry/fallback wrapper (ReliableProvider)
    router.rs       -- Model routing (hint-based dispatch)
    mod.rs          -- Factory, API key resolution, error sanitization

  channels/         -- Messaging platform integrations
    traits.rs       -- Channel trait (send, listen, health_check)
    cli.rs          -- CLI interactive channel
    telegram.rs     -- Telegram Bot API (long-polling)
    discord.rs      -- Discord WebSocket Gateway
    slack.rs        -- Slack Web API
    whatsapp.rs     -- WhatsApp Business Cloud API
    imessage.rs     -- iMessage (macOS)
    matrix.rs       -- Matrix protocol
    email_channel.rs -- Email (SMTP/IMAP via lettre)
    irc.rs          -- IRC (TLS, SASL, NickServ)
    mod.rs          -- Channel factory, system prompt builder

  tools/            -- Agent capabilities
    traits.rs       -- Tool trait (name, description, parameters_schema, execute)
    shell.rs        -- Shell command execution (security-gated)
    file_read.rs    -- File reading (path-validated)
    file_write.rs   -- File writing (path-validated)
    memory_store.rs -- Store to memory
    memory_recall.rs -- Query memory
    memory_forget.rs -- Delete from memory
    browser_open.rs -- Open URLs in Brave (allowlist-gated)
    browser.rs      -- Full browser automation
    screenshot.rs   -- Screen capture
    image_info.rs   -- Image metadata + base64 encoding
    composio.rs     -- Composio 1000+ OAuth app bridge
    mod.rs          -- Tool registry factory

  memory/           -- Persistence and search engine
    traits.rs       -- Memory trait (store, recall, get, list, forget, count)
    sqlite.rs       -- SQLite backend with FTS5 + vector search
    markdown.rs     -- Markdown file backend
    embeddings.rs   -- EmbeddingProvider trait (OpenAI, custom URL, noop)
    vector.rs       -- Cosine similarity + hybrid merge function
    chunker.rs      -- Line-based markdown chunker with heading preservation
    hygiene.rs      -- Session archiving + retention cleanup
    mod.rs          -- Memory factory

  security/         -- Policy enforcement
    policy.rs       -- SecurityPolicy, AutonomyLevel, CommandRiskLevel, ActionTracker
    pairing.rs      -- Gateway pairing (6-digit code, bearer token, lockout)
    secrets.rs      -- ChaCha20-Poly1305 encrypted credential store
    mod.rs          -- Security module exports

  gateway/          -- HTTP webhook server
    mod.rs          -- Axum-based gateway (health, pair, webhook, whatsapp endpoints)

  config/           -- Configuration system
    schema.rs       -- Full config schema (17+ config sections)
    mod.rs          -- Config loading, merging, TOML serialization, env overrides

  runtime/          -- Platform abstraction
    traits.rs       -- RuntimeAdapter trait
    native.rs       -- Native runtime (Mac/Linux/Pi)
    docker.rs       -- Docker container runtime
    mod.rs          -- Runtime factory

  daemon/           -- Long-running supervisor
    mod.rs          -- Component supervisor with exponential backoff restart

  observability/    -- Metrics and tracing
    traits.rs       -- Observer trait (record_event, record_metric)
    noop.rs         -- No-op observer
    log.rs          -- Log-based observer
    multi.rs        -- Multi-backend observer
    otel.rs         -- OpenTelemetry OTLP exporter
    mod.rs          -- Observer factory

  tunnel/           -- Secure tunneling
    cloudflare.rs   -- Cloudflare Tunnel
    tailscale.rs    -- Tailscale Funnel/Serve
    ngrok.rs        -- ngrok
    custom.rs       -- Custom tunnel command
    none.rs         -- No tunnel
    mod.rs          -- Tunnel factory

  heartbeat/        -- Periodic task engine
    engine.rs       -- HEARTBEAT.md parser + task collector
    mod.rs

  cron/             -- Scheduled tasks
    scheduler.rs    -- Cron expression evaluator + job runner
    mod.rs

  skills/           -- User-defined capabilities
    mod.rs          -- TOML manifest + SKILL.md loader

  skillforge/       -- Skill discovery and integration
    scout.rs, evaluate.rs, integrate.rs, mod.rs

  integrations/     -- 50+ integration registry
    registry.rs     -- Integration catalog
    mod.rs

  onboard/          -- Setup wizard
    wizard.rs       -- 7-step interactive wizard
    mod.rs          -- Quick setup + channels-only repair

  doctor/           -- System diagnostics
    mod.rs

  health/           -- Runtime health tracking
    mod.rs          -- Component health snapshot (JSON)

  service/          -- OS service management
    mod.rs          -- systemd/launchd user service lifecycle
```

---

## 3. Core Trait Architecture

ZeroClaw's extensibility is built on 8 core traits. Each trait defines a contract that can be implemented by any backend, and factories wire implementations based on config.

### 3.1 `Provider` Trait (`src/providers/traits.rs`)

```rust
#[async_trait]
pub trait Provider: Send + Sync {
    async fn chat(&self, message: &str, model: &str, temperature: f64) -> Result<String>;
    async fn chat_with_system(...) -> Result<String>;
    async fn chat_with_history(messages: &[ChatMessage], ...) -> Result<String>;
    async fn warmup(&self) -> Result<()>;
}
```

- **22+ provider implementations** via the factory pattern in `providers/mod.rs`
- Primary providers (OpenRouter, Anthropic, OpenAI, Ollama, Gemini) have custom implementations
- 15+ providers use the `OpenAiCompatibleProvider` generic adapter
- `ReliableProvider` wraps any provider with retry + exponential backoff + fallback chains
- `RouterProvider` dispatches `hint:<name>` model strings to different provider+model combos
- API key resolution follows a 3-tier cascade: explicit config > provider-specific env var > generic env var

### 3.2 `Channel` Trait (`src/channels/traits.rs`)

```rust
#[async_trait]
pub trait Channel: Send + Sync {
    fn name(&self) -> &str;
    async fn send(&self, message: &str, recipient: &str) -> Result<()>;
    async fn listen(&self, tx: mpsc::Sender<ChannelMessage>) -> Result<()>;
    async fn health_check(&self) -> bool;
}
```

- **9 channel implementations**: CLI, Telegram, Discord, Slack, WhatsApp, iMessage, Matrix, Email, IRC
- Channels use `tokio::sync::mpsc` for inbound message delivery
- All channels enforce sender allowlists (empty = deny all, `"*"` = allow all)
- Discord uses WebSocket gateway via `tokio-tungstenite`
- WhatsApp uses Meta Cloud API webhooks with HMAC-SHA256 signature verification

### 3.3 `Tool` Trait (`src/tools/traits.rs`)

```rust
#[async_trait]
pub trait Tool: Send + Sync {
    fn name(&self) -> &str;
    fn description(&self) -> &str;
    fn parameters_schema(&self) -> serde_json::Value;
    async fn execute(&self, args: serde_json::Value) -> Result<ToolResult>;
}
```

- **12 tool implementations**: shell, file_read, file_write, memory_store, memory_recall, memory_forget, browser_open, browser, screenshot, image_info, composio
- Tool calls use XML-style `<tool_call>` tags parsed from LLM responses
- All tools return structured `ToolResult { success, output, error }`
- Shell tool validates commands against SecurityPolicy (allowlist + risk classification)
- File tools validate paths against workspace scoping + forbidden path lists

### 3.4 `Memory` Trait (`src/memory/traits.rs`)

```rust
#[async_trait]
pub trait Memory: Send + Sync {
    fn name(&self) -> &str;
    async fn store(&self, key: &str, content: &str, category: MemoryCategory) -> Result<()>;
    async fn recall(&self, query: &str, limit: usize) -> Result<Vec<MemoryEntry>>;
    async fn get(&self, key: &str) -> Result<Option<MemoryEntry>>;
    async fn list(&self, category: Option<&MemoryCategory>) -> Result<Vec<MemoryEntry>>;
    async fn forget(&self, key: &str) -> Result<bool>;
    async fn count(&self) -> Result<usize>;
    async fn health_check(&self) -> bool;
}
```

- **Two backends**: SQLite (with hybrid search) and Markdown (file-based)
- SQLite backend implements a full-stack search engine:
  - **Vector DB**: Embeddings stored as BLOB, cosine similarity search
  - **Keyword Search**: FTS5 virtual tables with BM25 scoring
  - **Hybrid Merge**: Weighted merge of vector + keyword scores (configurable weights)
  - **Embeddings**: `EmbeddingProvider` trait (OpenAI, custom URL, noop)
  - **Chunking**: Line-based markdown chunker with heading preservation
  - **Caching**: SQLite `embedding_cache` table with LRU eviction
- Categories: Core, Daily, Conversation, Custom(String)

### 3.5 `Observer` Trait (`src/observability/traits.rs`)

```rust
pub trait Observer: Send + Sync + 'static {
    fn record_event(&self, event: &ObserverEvent);
    fn record_metric(&self, metric: &ObserverMetric);
    fn flush(&self);
    fn name(&self) -> &str;
}
```

- **4 implementations**: Noop, Log, Multi, OTel
- Events: AgentStart, AgentEnd, ToolCall, ChannelMessage, HeartbeatTick, Error
- Metrics: RequestLatency, TokensUsed, ActiveSessions, QueueDepth
- OTel backend exports traces and metrics via OTLP (HTTP-proto, reqwest blocking client)

### 3.6 `RuntimeAdapter` Trait (`src/runtime/traits.rs`)

```rust
pub trait RuntimeAdapter: Send + Sync {
    fn name(&self) -> &str;
    fn has_shell_access(&self) -> bool;
    fn has_filesystem_access(&self) -> bool;
    fn storage_path(&self) -> PathBuf;
    fn supports_long_running(&self) -> bool;
    fn memory_budget(&self) -> u64;
    fn build_shell_command(&self, command: &str, workspace_dir: &Path) -> Result<Command>;
}
```

- **Native runtime**: Full shell/filesystem access, zero overhead
- **Docker runtime**: Containerized execution with configurable image, network isolation, CPU/memory limits, read-only rootfs, workspace mounting, and allowed workspace root validation
- Unsupported runtime kinds fail fast with a clear error

---

## 4. Security Architecture

Security is enforced at **every layer** through a defense-in-depth model:

### 4.1 SecurityPolicy (`src/security/policy.rs`)

| Layer | Mechanism |
|-------|-----------|
| **Autonomy levels** | ReadOnly (observe only), Supervised (approval for risky ops), Full (within policy bounds) |
| **Command allowlist** | Only explicitly listed commands are executable; validates all segments of piped/chained commands |
| **Command risk classification** | Low (read-only), Medium (state-changing), High (destructive/network) |
| **Injection prevention** | Blocks subshell operators (`` ` ``, `$(`, `${`), output redirections (`>`), and newline injection |
| **Path validation** | Blocks path traversal (`..`), null byte injection, URL-encoded traversal, absolute paths (when workspace-scoped) |
| **Symlink escape detection** | `is_resolved_path_allowed` validates canonical paths stay within workspace after resolution |
| **Forbidden paths** | 14 system directories + 4 sensitive dotfiles blocked by default |
| **Rate limiting** | Sliding-window action tracker with configurable max actions/hour |

### 4.2 Gateway Security (`src/gateway/mod.rs`)

| Feature | Detail |
|---------|--------|
| **Localhost-only binding** | Binds to `127.0.0.1` by default; refuses `0.0.0.0` without tunnel or explicit opt-in |
| **Pairing protocol** | 6-digit one-time code exchanged for bearer token via `POST /pair` |
| **Bearer token auth** | All `/webhook` requests require `Authorization: Bearer <token>` |
| **Webhook secret** | Optional `X-Webhook-Secret` header for additional auth layer |
| **Rate limiting** | Separate sliding-window rate limiters for `/pair` (10/min) and `/webhook` (60/min) |
| **Idempotency** | `X-Idempotency-Key` header prevents duplicate processing (300s TTL) |
| **Body limits** | 64KB max request body (prevents memory exhaustion) |
| **Timeouts** | 30s request timeout (prevents slow-loris) |
| **WhatsApp signature verification** | HMAC-SHA256 (`X-Hub-Signature-256`) with constant-time comparison |
| **Error sanitization** | API keys scrubbed from error messages (`sk-`, `xoxb-`, `xoxp-` prefixes) |

### 4.3 Encrypted Secrets (`src/security/secrets.rs`)

- ChaCha20-Poly1305 AEAD encryption for API keys and tokens
- Local key file stored in `~/.zeroclaw/`
- Enabled by default (`secrets.encrypt = true`)

---

## 5. Agent Loop Architecture

The agent loop (`src/agent/loop_.rs`) implements a **tool-use agentic loop** with the following flow:

```
User Message
    |
    v
[Enrich with memory context]  <-- recall top-5 relevant memories
    |
    v
[Build system prompt]         <-- workspace MD files + tool instructions + skills
    |
    v
[Send to LLM via Provider]
    |
    v
[Parse response]
    |
    +-- No tool calls --> Final response (print + save to memory)
    |
    +-- Has <tool_call> tags -->
          |
          [Execute each tool via Tool trait]
          |
          [Record tool results via Observer]
          |
          [Append results to history]
          |
          [Loop back to LLM] (max 10 iterations)
```

Key design decisions:
- **XML-style tool calling**: Uses `<tool_call>` / `</tool_call>` tags rather than provider-specific function calling APIs, making it provider-agnostic
- **History trimming**: Caps conversation history at 50 non-system messages, preserving the system prompt
- **Auto-save**: Automatically persists conversation turns to memory if `auto_save` is enabled

---

## 6. Daemon / Supervisor Architecture

The daemon (`src/daemon/mod.rs`) runs as a long-lived process managing four supervised components:

```
Daemon
  |
  +-- Gateway (HTTP server)
  +-- Channels (Telegram, Discord, etc.)
  +-- Heartbeat (periodic task engine)
  +-- Scheduler (cron job runner)
  +-- State Writer (health JSON flush every 5s)
```

Each component runs in a `spawn_component_supervisor` wrapper that provides:
- **Automatic restart** on failure or unexpected exit
- **Exponential backoff** (configurable initial/max, doubles after each failure)
- **Backoff reset** on clean exit (component ran successfully before stopping)
- **Health tracking** via `crate::health` module (ok/error state, restart count, last error)
- **Graceful shutdown** on Ctrl+C (aborts all handles)

---

## 7. Configuration System

### 7.1 Schema (`src/config/schema.rs`)

The config system uses TOML (`~/.zeroclaw/config.toml`) with 17+ configuration sections:

| Section | Purpose |
|---------|---------|
| Root | API key, provider, model, temperature |
| `[memory]` | Backend, auto-save, embedding config, hybrid search weights |
| `[gateway]` | Port, host, pairing, rate limits, idempotency |
| `[autonomy]` | Autonomy level, workspace scoping, allowed commands, forbidden paths |
| `[runtime]` | Runtime kind (native/docker), Docker settings |
| `[reliability]` | Provider retries, backoff, fallback chain, scheduler settings |
| `[[model_routes]]` | Hint-based model routing rules |
| `[heartbeat]` | Periodic task engine settings |
| `[tunnel]` | Tunnel provider (none/cloudflare/tailscale/ngrok/custom) |
| `[channels_config]` | CLI, Telegram, Discord, Slack, WhatsApp, iMessage, Matrix, Email, IRC |
| `[composio]` | Composio OAuth app bridge |
| `[secrets]` | Encrypted credential store |
| `[browser]` | Browser tool allowlist |
| `[identity]` | OpenClaw (MD files) or AIEOS (JSON) identity format |
| `[observability]` | Observer backend (none/log/otel) |

### 7.2 Config Resolution

1. Load from `~/.zeroclaw/config.toml` (created by `onboard` wizard)
2. Apply environment variable overrides (`ZEROCLAW_*`, `API_KEY`, `PORT`, etc.)
3. Computed paths (`workspace_dir`, `config_path`) are injected post-deserialization
4. Atomic file save with temp file + fsync + rename + backup/rollback

---

## 8. Dependency Architecture

The project is intentionally minimal in dependencies. Key choices:

| Category | Crate | Rationale |
|----------|-------|-----------|
| **CLI** | `clap` (derive) | Fast, zero-copy argument parsing |
| **Async** | `tokio` (feature-optimized) | Multi-thread runtime with selective features |
| **HTTP Client** | `reqwest` (rustls-tls) | No OpenSSL dependency; pure Rust TLS |
| **HTTP Server** | `axum` + `tower` + `tower-http` | Lightweight, composable HTTP/1.1 with middleware |
| **Serialization** | `serde` + `serde_json` + `toml` | Config + API payload handling |
| **Database** | `rusqlite` (bundled) | Embedded SQLite with zero external deps |
| **Crypto** | `chacha20poly1305`, `hmac`, `sha2` | AEAD encryption + webhook signature verification |
| **WebSocket** | `tokio-tungstenite` (rustls) | Discord gateway connection |
| **Observability** | `tracing` + `opentelemetry` + `prometheus` | Structured logging + OTLP export + metrics |
| **Error handling** | `anyhow` + `thiserror` | Ergonomic error propagation |

Release profile optimizations:
- `opt-level = "z"` (optimize for size)
- `lto = true` (link-time optimization)
- `codegen-units = 1` (better optimization)
- `strip = true` (remove debug symbols)
- `panic = "abort"` (reduce binary size)

---

## 9. Build and Deployment

### 9.1 Docker

Multi-stage Dockerfile with 4 stages:

| Stage | Base | Purpose |
|-------|------|---------|
| `builder` | `rust:1.93-slim-bookworm` | Dependency caching + release build + strip |
| `permissions` | `busybox` | Directory structure + minimal config + chown |
| `dev` | `debian:bookworm-slim` | Development image with debug tools (curl, git, vim) |
| `release` | `gcr.io/distroless/cc-debian12:nonroot` | Production image (minimal attack surface) |

Both images run as non-root user (UID 65534), expose port 3000, and default to the gateway command.

### 9.2 CI/CD (GitHub Actions)

| Workflow | Triggers | Jobs |
|----------|----------|------|
| `ci.yml` | Push to main/develop, PRs to main | Change detection, Format + Lint (rustfmt + clippy), Test (cargo test), Build (release smoke), docs-only fast path |
| `docker.yml` | Push to main, tags `v*`, PR changes to Docker files | Multi-platform build (amd64 + arm64 for tags), GHCR push, PR smoke test |
| `security.yml` | Security scanning | Dependency audit |
| `release.yml` | Release automation | Binary distribution |
| `labeler.yml` | PR labeling automation | Auto-label by file paths |
| `stale.yml` | Issue/PR maintenance | Mark stale issues |
| `auto-response.yml` | Issue triage | Auto-respond to new issues |
| `workflow-sanity.yml` | Workflow validation | YAML syntax checks |

The CI pipeline uses Rust caching (`Swatinem/rust-cache`), concurrency groups to cancel stale runs, and a docs-only fast path that skips heavy Rust jobs for documentation-only changes.

### 9.3 Pre-push Hook

```bash
git config core.hooksPath .githooks
```

Runs `cargo fmt --check`, `cargo clippy -- -D warnings`, and `cargo test` before every push.

---

## 10. Test Architecture

The project has **1,017+ tests** organized as:

- **Unit tests**: Inline `#[cfg(test)] mod tests` in every module (co-located with implementation)
- **Integration tests**: `tests/` directory with focused scenarios (memory comparison, WhatsApp webhook security, dockerignore)
- **Security checklist tests**: Dedicated test blocks verifying all items from the community security checklist
- **Factory tests**: Every provider, channel, tool, and memory backend has factory wiring tests
- **Edge case tests**: Command injection, path traversal, rate limiter boundaries, serde backward compatibility

Test tooling:
- `tokio-test` for async test utilities
- `tempfile` for isolated filesystem tests
- Mock implementations of `Provider`, `Memory`, and `Channel` traits for unit testing

---

## 11. Data Flow Diagram

### 11.1 Single Message Flow

```
User CLI Input
    |
    v
main.rs (clap parse) --> agent::run()
    |
    v
Config::load_or_init() --> SecurityPolicy::from_config()
    |                         |
    v                         v
create_memory()          create_observer()
    |                         |
    v                         v
create_routed_provider()  create_runtime()
    |                         |
    v                         v
build_system_prompt()    all_tools_with_runtime()
    |
    v
agent_turn() loop:
    |
    +-> Provider.chat_with_history()
    |       |
    |       v
    |   parse_tool_calls()
    |       |
    |       +-- text only --> return response
    |       |
    |       +-- <tool_call> --> Tool.execute() --> append result --> loop
    |
    v
Print response + auto-save to Memory
```

### 11.2 Gateway Webhook Flow

```
HTTP POST /webhook
    |
    v
Rate limit check (sliding window)
    |
    v
Bearer token authentication (PairingGuard)
    |
    v
Optional X-Webhook-Secret validation (constant-time compare)
    |
    v
Idempotency check (X-Idempotency-Key)
    |
    v
Auto-save to Memory (if enabled)
    |
    v
Provider.chat() --> JSON response
```

---

## 12. Key Architectural Strengths

1. **True zero-lock-in**: Every subsystem is a trait. Providers, channels, tools, memory, observability, runtime, and tunnels are all swappable via config.

2. **Defense-in-depth security**: Multiple independent security layers (autonomy levels, command allowlists, risk classification, path validation, injection prevention, rate limiting, pairing, encrypted secrets).

3. **Embedded full-stack search**: The SQLite memory backend implements vector similarity + keyword search + hybrid merge without any external services (no Pinecone, no Elasticsearch, no LangChain).

4. **Resilient by default**: Provider retry with exponential backoff, fallback chains, daemon component supervisors with auto-restart, and configurable reliability parameters.

5. **Minimal footprint**: Careful dependency selection, feature-gated crate imports, and aggressive release optimization yield a ~3.4MB binary with <5MB RAM usage.

6. **Provider agnostic tool calling**: XML-style `<tool_call>` tags work with any LLM provider rather than being tied to a specific function-calling API.

---

## 13. Areas for Future Evolution

| Area | Current State | Potential Direction |
|------|--------------|---------------------|
| **Runtime** | Native + Docker | WASM, edge runtimes (Cloudflare Workers) |
| **Tool calling** | XML-style parsing | Native OpenAI/Anthropic function calling for supported providers |
| **Streaming** | Full response buffering | Token-by-token streaming for interactive UX |
| **Multi-agent** | Single agent loop | Multi-agent orchestration / delegation |
| **Persistence** | SQLite + Markdown | PostgreSQL adapter for team deployments |
| **Auth** | Bearer token pairing | OAuth2 / OIDC for multi-user scenarios |
