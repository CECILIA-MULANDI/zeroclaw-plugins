# lending-health, a DeFi guardian for Kamino on Solana

A self-hosted ZeroClaw agent that watches Kamino Lend positions on Solana mainnet and pings your Telegram only when a position's health drops into the amber or red zone. Silent on green. Read-only. Runs on cron with no clicks required to keep alive.

## What it does

Every N minutes, ZeroClaw's cron scheduler runs one agent turn with a fixed prompt: *"Use `lending_health` with wallet=X. Read the alert field. If amber or red, send me the summary. If green, reply OK."*

- The agent picks the `lending_health` tool.
- The WASM plugin discovers the wallet's obligations on Kamino's Main Market, fetches per-position metrics, and computes a green/amber/red tier per position plus a worst-tier overall alert.
- A compact 200-token JSON report goes back to the agent.
- If any position is amber or red, the summary lands in Telegram. Otherwise the chat stays quiet.

Interactive path also works: DM the bot "check my lending health for wallet X" and you get the full per-position breakdown, gated by a Telegram "Approve / Deny / Always" checkpoint on the first tool call.

## Who it's for

Anyone with a live Kamino Lend obligation who does not want to open Kamino's UI five times a day to see if their leveraged position is still safe.

## Which ZeroClaw features it uses

- **Telegram channel** (native): one-user allowlist via `zeroclaw channel bind-telegram`.
- **Cron scheduler**: agent cron `*/5 * * * *` with a fixed prompt, using `zeroclaw cron add ... --agent lending --prompt`.
- **WASM plugin runtime**: source-built ZeroClaw host with `--features plugins-wasm-cranelift`, `plugins.enabled = true`.
- **Supervised risk profile**: `lending_health` in `auto_approve` for the unattended cron path. Interactive turns still hit a Telegram approval prompt on first-touch of any non-whitelisted tool.
- **Config-encrypted secrets**: `bot_token` and Gemini `api_key` stored as `enc2:...` at rest, decrypted at load.
- **Gemini provider** (`gemini-2.0-flash`, free tier): the LLM's only job is picking the tool, passing the wallet, and formatting the result. Everything domain-specific runs in the plugin.

## What I built

One WASM tool plugin: `lending-health`.

Repo: https://github.com/CECILIA-MULANDI/zeroclaw-plugins/tree/bounty/lending-health/plugins/lending-health

- **Pure Rust core** in `src/lending_health.rs`: parses Kamino v2 obligation history JSON, computes health BPS, categorises green/amber/red per obligation, aggregates worst-tier across positions. No wasm dependency in the core, compiles and unit-tests on the host.
- **Thin `#[cfg(target_family = "wasm")]` shim** in `src/lib.rs`: `wit-bindgen` against `wit/v0`, matches the reference layout of `plugins/redact-text`.
- **Host-run tests** in `tests/lending_health.rs` against real captured Kamino payloads, no live network in tests.
- **Declared permissions**: `["http_client", "config_read"]`. Outbound HTTPS only, own config section only.
- **Compact output shape** (roughly 200 tokens): `{alert, summary, wallet, market_pubkey, positions[...]}` so the model never receives raw obligation blobs.

## What I composed

- ZeroClaw stock daemon, Telegram channel, cron scheduler, supervised risk profile. All off-the-shelf, no forks.
- One cron entry with a 3-sentence prompt.
- One `[risk_profiles.supervised]` block adding `lending_health` to `auto_approve` so the cron path runs unattended.
- One `[channels.telegram.lending]` block (`enabled = true`, `bot_token`).
- One `[providers.models.gemini.default]` block (`model = "gemini-2.0-flash"`, `api_key`).

## Custody tier and threat model

**Tier: T0 (Read).** The bounty's sweet spot for this use case.

- Zero keys held. Zero signing. Zero transaction submission.
- The plugin holds `HttpClient` + `ConfigRead` and can only reach `api.kamino.finance` for JSON reads. No RPC key required (Kamino's public API is unauthenticated).
- Attack surface: an operator-controlled wallet pubkey goes in, a shaped report comes out. No prompt-injected string can cause funds to move because there is no code path in the tool that could move funds.
- Third-party trust declared: **Kamino's public API** is the single external dependency. If it lies about position health, we alert incorrectly, but no funds move. Fallback: `api_base_url` config field accepts any HTTPS endpoint, so operators can point at their own Kamino indexer.
- Redaction default: ZeroClaw's outbound `high_entropy_tokens` redactor was disabled for the demo since a Solana wallet pubkey is a public read-only address, not a secret. Operators who want conservative behaviour leave it on.

## Reproducibility (set up in an evening)

1. Clone ZeroClaw runtime, `cargo build --release --features plugins-wasm-cranelift` (needs Rust 1.96+).
2. Clone this fork, `cd plugins/lending-health && cargo build --release --target wasm32-wasip2`, then `zeroclaw plugin install .`.
3. Create a Telegram bot via `@BotFather`, paste token into `[channels.telegram.<alias>].bot_token`.
4. Get a free Gemini API key at ai.google.dev, paste into `[providers.models.gemini.default].api_key`.
5. Bind your Telegram user id: `zeroclaw channel bind-telegram <id> --alias <alias>`.
6. Add the cron: `zeroclaw cron add '*/15 * * * *' '<the prompt>' --agent lending --prompt`.
7. `zeroclaw daemon`.

Sanitised full `config.toml` in the repo at `plugins/lending-health/config.example.toml`. Every `enc2:` blob and every `api_key` reduced to `<REDACTED>`.

## What is not in scope

- No trading. No mint allowlists (we don't hold keys).
- No SPL Token-2022 TLV parsing (Kamino positions are enough).
- No prompt-injection funds-moving test since we're T0 and there are no funds to move. Structural argument in the threat model above.
