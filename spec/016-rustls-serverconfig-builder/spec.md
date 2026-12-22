# 016 — Migrate test HTTPS server off deprecated rustls::ServerConfig::builder

Status: proposed (PR #163 / issue QQ-19 on branch `dependabot/cargo/rustls-0.23.49`, base `abcc1ece0fec2f77a88883d72f70e8dfa93fc34b`).

## Purpose and scope

Resolve the compilation failure introduced by Dependabot bumping `rustls` from `0.23.48` to `0.23.49` in PR #163 (`src/test_support.rs:70`: `error: use of deprecated associated function rustls::ServerConfig::builder: use builder_with_provider() instead` under `-D warnings`) without suppressing warnings, changing public crate APIs, or altering dependency versions.

## Prioritized stories and independent acceptance tests

### P1: Clean compilation across all CI lint and test targets
- **AC-001:** Given `rustls` `0.23.49` in `Cargo.lock`, when Clippy runs with `-D warnings` via `cargo clippy --locked --all-targets -- -D warnings`, `cargo clippy --all-targets -- -D warnings`, `cargo clippy --no-default-features --features rustls --all-targets -- -D warnings`, and `cargo clippy --target wasm32-unknown-unknown --all-targets -- -D warnings`, then all four commands exit 0 with zero errors or warnings.

### P1: Unchanged HTTPS test fixture behavior
- **AC-002:** Given the updated `MockHttpsServer::new`, when native (`default` / `native-tls`) and `rustls`-feature test suites and doc tests run, then `MockHttpsServer` serves self-signed TLS over localhost and all non-Docker tests pass without crypto-provider panics or behavioral regressions.

### P1: No deprecation suppression or collateral manifest churn
- **AC-003:** Given the final diff, when inspected against `abcc1ece0fec2f77a88883d72f70e8dfa93fc34b`, then `src/test_support.rs` uses `ServerConfig::builder_with_provider(...)` without `#[allow(deprecated)]`, and `Cargo.toml`, `Cargo.lock`, public crate APIs, and `.github/workflows/` remain unchanged.

## Functional requirements

- **FR-001:** `MockHttpsServer::new` in `src/test_support.rs` MUST construct `rustls::ServerConfig` via `ServerConfig::builder_with_provider(...)` with safe default protocol versions instead of deprecated `ServerConfig::builder()`.
- **FR-002:** The fix MUST NOT use `#[allow(deprecated)]` or weaken `-D warnings` / Clippy lint settings.
- **FR-003:** Both `native-tls` (default) and `rustls` (`--no-default-features --features rustls`) native test builds MUST compile cleanly and pass all non-Docker tests without crypto-provider initialization failures.
- **FR-004:** Public crate APIs, feature flags, `Cargo.toml`, `Cargo.lock`, and GitHub Actions workflows MUST remain unchanged.

## Commands

- `cargo clippy --locked --all-targets -- -D warnings`
- `cargo clippy --all-targets -- -D warnings`
- `cargo clippy --no-default-features --features rustls --all-targets -- -D warnings`
- `cargo clippy --target wasm32-unknown-unknown --all-targets -- -D warnings`
- `cargo test --all-targets`
- `cargo test --no-default-features --features rustls --all-targets`
- `cargo test --doc`
- `node scripts/check-doc-links.mjs`
- `scripts/test.sh fast` (when `wasm-pack`, Node, and the `wasm32-unknown-unknown` target are available locally; report any unavailable tool honestly)

## Boundaries

- **Always:** Follow `test-driven-development`, `security-and-hardening`, and `performance-optimization`; run full Clippy and test verification across TLS feature combinations.
- **Ask first:** Any change to `Cargo.toml`, `Cargo.lock`, public Rust/WASM APIs, or `.github/workflows/`.
- **Never:** Add `#[allow(deprecated)]`, weaken lint rules, alter Dependabot's `rustls 0.23.49` bump, or commit secrets.

## Success criteria

- **SC-001:** All four Clippy commands pass with `-D warnings` (or any unavailable target toolchain is reported explicitly).
- **SC-002:** Native and `rustls` test suites plus doc tests pass with `MockHttpsServer` exercising TLS handshakes.
- **SC-003:** `node scripts/check-doc-links.mjs` and the diff-scope check (only `src/test_support.rs` modified by the implementation task) pass.

## Out of Scope

- Upgrading other dependencies (including `rustls` major versions or unrelated Dependabot PRs).
- Refactoring `MockHttpsServer` beyond TLS `ServerConfig` builder construction and verifying its crypto-provider setup.
- Modifying the real-Apollo Docker integration test harness.
