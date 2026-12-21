# 016 — Implementation Plan

Source spec: [spec.md](spec.md). Contracts: [contracts.md](contracts.md). Tasks: [tasks.md](tasks.md).

## Overview

Deliver a single, tightly scoped task (`T1`) updating `src/test_support.rs` on a dedicated coder branch created from `dependabot/cargo/rustls-0.23.49`. After local verification across all Clippy and test configurations, the Leader reviews and merges `T1` back into `dependabot/cargo/rustls-0.23.49` to fix PR #163.

## Architecture decisions

1. Use `ServerConfig::builder_with_provider(Arc::new(rustls::crypto::aws_lc_rs::default_provider())).with_safe_default_protocol_versions()` rather than `#[allow(deprecated)]` so the fixture stays forward-compatible with `rustls` `0.23.49+` and satisfies `-D warnings`.
2. Verify `CRYPTO_PROVIDER_INIT` under both default (`native-tls`) and `--no-default-features --features rustls` test binaries before deciding whether to retain or remove it, preventing panics when `reqwest/rustls-tls` (`ring`) and dev-dependency `rustls` (`aws_lc_rs`) are both compiled.
3. Leave `Cargo.toml`, `Cargo.lock`, public modules, and `.github/workflows/` untouched.

## Task index

- `T1` — Migrate `MockHttpsServer::new` in `src/test_support.rs` to `ServerConfig::builder_with_provider()` and verify all lint/test targets (prerequisites: reviewer approval of planning commit SHA; size: XS, 1 file).

## Verification checkpoints

- **Before implementation (TDD red):** Confirm `cargo clippy --locked --all-targets -- -D warnings` fails on `src/test_support.rs:70` (`rustls::ServerConfig::builder` deprecation).
- **After implementation (TDD green):** Confirm all Clippy targets (`--locked`, default, `--no-default-features --features rustls`, `--target wasm32-unknown-unknown`), native and `rustls` test suites, doc tests, and `node scripts/check-doc-links.mjs` pass cleanly.

## Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Removing `CRYPTO_PROVIDER_INIT` could panic `reqwest` under `--no-default-features --features rustls` when both `ring` and `aws-lc-rs` are active | High (test failures) | Run `cargo test --no-default-features --features rustls --all-targets` exercising HTTPS tests; retain `CRYPTO_PROVIDER_INIT` if needed |
| Pushing to `dependabot/cargo/rustls-0.23.49` disables Dependabot auto-rebase | Low | Explicitly confirmed by user on QQ-19 |
