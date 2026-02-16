# Website / Web-Surface Architecture (ZeroClaw)

This repository is **not a traditional frontend website** (no React/Next/Vite, no HTML/CSS build). Its “website” surface is an **HTTP gateway** implemented in Rust that exposes a small set of routes for health checks and inbound webhooks (plus optional WhatsApp webhooks).

This document describes the technical architecture of that web surface and how it integrates with the rest of the ZeroClaw runtime.

## What the “website” is in this repo

- **Executable**: `zeroclaw` (Rust CLI)
- **Web server**: `src/gateway/mod.rs` (Axum on Tokio)
- **Primary purpose**: accept inbound HTTP requests (webhooks), authenticate them, optionally persist to memory, call an LLM provider, return responses.

There is no browser-rendered UI or SSR layer in this repository; the gateway is an **API-style service**.

## High-level component architecture

```mermaid
flowchart TB
  Client[Webhook client / Chat app webhook] -->|HTTP| Gateway[Axum Gateway<br/>/health /pair /webhook /whatsapp]

  subgraph Security[Security boundaries]
    Pairing[Pairing guard<br/>6-digit OTP -> bearer token]
    Secret[X-Webhook-Secret<br/>(optional)]
    Limits[Body limit 64KB<br/>Timeout 30s<br/>Rate limit/min<br/>Idempotency TTL]
    Bind[Refuse public bind<br/>unless tunnel or allow_public_bind]
  end

  Gateway --> Pairing
  Gateway --> Secret
  Gateway --> Limits
  Gateway --> Bind

  Gateway --> Memory[Memory backend<br/>SQLite / Markdown / None]
  Gateway --> Provider[Provider trait<br/>OpenRouter/OpenAI/Anthropic/etc]
  Provider -->|HTTPS| LLM[External LLM APIs]
  Gateway --> Client

  Tunnel[Tunnel trait<br/>cloudflare/tailscale/ngrok/custom] -. optional .-> Gateway
```

## Web gateway runtime (Axum) architecture

### Server stack

- **Async runtime**: Tokio
- **HTTP server**: Axum 0.7 (Hyper under the hood)
- **Middleware**:
  - `RequestBodyLimitLayer` enforces **64KB max body**
  - `TimeoutLayer` enforces **30s request timeout**

### Routes

Implemented in `src/gateway/mod.rs`:

- **`GET /health`**
  - Public by design; returns `"status": "ok"`, paired status, and a runtime health snapshot.
- **`POST /pair`**
  - First-connect bootstrap auth:
    - Client sends `X-Pairing-Code: <6 digits>`
    - Server returns a bearer token (`zc_<uuid>`)
  - Brute-force resistant (pair endpoint is also rate-limited).
- **`POST /webhook`**
  - Primary “chat via HTTP” endpoint: JSON body `{"message": "..."}`.
  - Auth layers (depending on config):
    - **Pairing**: `Authorization: Bearer <token>` (if `gateway.require_pairing = true`)
    - **Optional shared secret**: `X-Webhook-Secret: ...` (if configured)
  - Extras:
    - **Rate limiting** by client key (derived from `X-Forwarded-For` / `X-Real-IP`)
    - **Idempotency** via `X-Idempotency-Key` (in-memory TTL store)
  - Processing:
    - Optional memory store of incoming messages
    - Provider call: `Provider::chat(message, model, temperature)`
    - Returns JSON `{"response": "...", "model": "..."}` on success
- **`GET /whatsapp`** and **`POST /whatsapp`**
  - Optional WhatsApp webhook verification + message processing.
  - Supports Meta signature verification via `X-Hub-Signature-256` when an app secret is configured.

### Authentication and security model

The gateway uses a **layered defense-in-depth** approach:

- **Bind safety**: refuses binding to non-localhost unless:
  - a tunnel is configured (`tunnel.provider != "none"`), or
  - `gateway.allow_public_bind = true` is set explicitly.
- **Pairing (default-on)**:
  - One-time 6-digit code printed on first startup (only when no paired tokens exist).
  - Exchanges code for bearer token via `POST /pair`.
  - Stored tokens are **SHA-256 hashed** in config to avoid plaintext persistence (`src/security/pairing.rs`).
  - Brute-force lockout after repeated failures.
- **Optional “shared secret” header**:
  - `X-Webhook-Secret` (extra protection when you can provision it to callers).
- **Request hardening**:
  - body size limit + timeout to reduce slow-loris and memory pressure
  - per-client rate limiting for `/pair` and `/webhook`
  - idempotency to prevent accidental duplicate processing

### State management

Gateway handlers share an `AppState` (cloned, internally `Arc`-backed) containing:

- active `Provider` instance + model/temperature
- `Memory` implementation
- `PairingGuard`
- in-memory rate limiter + idempotency store
- optional `WhatsAppChannel` + optional WhatsApp app secret

This is **single-process, in-memory** coordination—good for simplicity, but it means:

- rate limits / idempotency are **per-instance** (not shared across replicas)
- horizontal scaling would require an external shared store if strict global limits are needed

## Data & integration architecture

### Providers (LLM backends)

- Implemented via a `Provider` trait (`src/providers/...`).
- The gateway constructs a provider through a factory (`providers::create_resilient_provider(...)`), allowing:
  - provider selection via config/env (`default_provider`)
  - retry/failover behavior (reliability config)
  - model selection per request (and optional model routing rules elsewhere in config)

### Memory (persistence)

Memory is a plug-in backend behind a `Memory` trait (`src/memory/...`), with default configuration pointing at **SQLite** (via `rusqlite` with bundled SQLite).

Gateway behavior:

- If `memory.auto_save = true`, inbound webhook messages are stored as conversation entries.
- Recall/search is used elsewhere in the agent runtime; the gateway itself is mostly “store + call provider + respond”.

### Channels vs gateway

The HTTP gateway is one ingress path. Other ingress paths are “channels” (Telegram/Discord/Slack/etc.) which run their own listeners and feed a central message bus in `src/channels/mod.rs`.

Conceptually:

- **Gateway**: stateless request/response HTTP handler, best for integrations and webhooks.
- **Channels**: long-lived connections/pollers, best for chat platforms.

## Deployment architecture

### Docker

- Multi-stage Dockerfile builds a small release binary and ships a **distroless** runtime image (`gcr.io/distroless/cc-debian12:nonroot`).
- Default container command runs the gateway bound on IPv6 any (`[::]`) and port 3000.
- Configuration is primarily via environment variables (e.g. `API_KEY`, `PROVIDER`, `ZEROCLAW_MODEL`, `ZEROCLAW_GATEWAY_PORT`).

### CI/CD (GitHub Actions)

- **CI** (`.github/workflows/ci.yml`):
  - docs-only fast path
  - `cargo fmt`, `cargo clippy -D warnings`, `cargo test`, `cargo build --release`
- **Docker** (`.github/workflows/docker.yml`):
  - builds and pushes images to GHCR on `main` and tags
  - PRs do a build smoke test and run `--version`
- **Release** (`.github/workflows/release.yml`):
  - builds artifacts for Linux/macOS/Windows on tag pushes and publishes a GitHub release

## Key architectural tradeoffs

- **Strengths**
  - Small surface area: a few routes, explicit security defaults.
  - Strong “secure by default” posture: pairing + localhost bind + limits.
  - Pluggable design: providers/memory/channels/tunnels are swappable behind traits.
  - Container story: distroless runtime for production.

- **Limitations (if you treat this like a scalable website/API)**
  - In-memory rate limiting and idempotency are not shared across replicas.
  - No built-in auth integrations (OAuth/JWT) beyond pairing + shared secret headers.
  - No frontend/UI; any “website” UI would be separate.

## Quick “how a request flows”

1. Client sends `POST /webhook` with JSON body `{"message":"..."}`.
2. Gateway applies:
   - body size limit + timeout
   - per-client rate limiting
   - pairing bearer auth (if enabled)
   - optional `X-Webhook-Secret` (if configured)
   - optional idempotency check
3. Gateway optionally stores message to memory.
4. Gateway calls `Provider::chat(...)` against the configured upstream model provider.
5. Gateway returns the model’s response as JSON.

