# 016 — Tasks

Source spec: [spec.md](spec.md). Contracts: [contracts.md](contracts.md). Plan: [plan.md](plan.md).

## Task T1: Migrate `MockHttpsServer` to `ServerConfig::builder_with_provider()`

- **Task ID:** `T1`
- **Prerequisites:** Reviewer approval of this planning commit SHA on `dependabot/cargo/rustls-0.23.49`.
- **Deliverable:** Minimal, warning-free update to `src/test_support.rs` replacing deprecated `ServerConfig::builder()` with `ServerConfig::builder_with_provider(...)` and `.with_safe_default_protocol_versions()`, plus verified lint and test evidence.
- **Affected files / interfaces:** `src/test_support.rs` (`MockHttpsServer::new`, internal test-only module). No changes to `Cargo.toml`, `Cargo.lock`, public APIs, or `.github/workflows/`.
- **Estimated scope:** XS (1 file).

### Acceptance criteria

- [ ] `src/test_support.rs` constructs `ServerConfig` via `ServerConfig::builder_with_provider(Arc::new(rustls::crypto::aws_lc_rs::default_provider())).with_safe_default_protocol_versions()` with no `#[allow(deprecated)]`.
- [ ] `CRYPTO_PROVIDER_INIT` is either retained for `reqwest/rustls-tls` default-provider compatibility or removed only after proving `cargo test --no-default-features --features rustls --all-targets` passes all HTTPS tests without it.
- [ ] `cargo clippy --locked --all-targets -- -D warnings`, `cargo clippy --all-targets -- -D warnings`, `cargo clippy --no-default-features --features rustls --all-targets -- -D warnings`, and `cargo clippy --target wasm32-unknown-unknown --all-targets -- -D warnings` (report if the `wasm32-unknown-unknown` target is unavailable) all exit 0.
- [ ] `cargo test --all-targets`, `cargo test --no-default-features --features rustls --all-targets`, `cargo test --doc`, and `node scripts/check-doc-links.mjs` all exit 0.
- [ ] No unintended edits outside `src/test_support.rs` (if a focused test for `MockHttpsServer` is added in `src/test_support.rs`, it passes under both `native-tls` and `rustls`).

### Verification and quality gates

- **TDD:** Record the failing check before editing (`cargo clippy --locked --all-targets -- -D warnings` failing on `src/test_support.rs:70`) and the passing checks after editing.
- **Security:** Confirm safe default TLS protocol versions (`with_safe_default_protocol_versions()`), localhost-only bind (`127.0.0.1:0`), test-only `#[cfg(test)]` scope, and no lint/warning suppression.
- **Performance:** `MockHttpsServer::new` is test-only setup; confirm the `ServerConfig` and crypto provider are constructed once per server instance and shared via `Arc<ServerConfig>`, not per connection.
