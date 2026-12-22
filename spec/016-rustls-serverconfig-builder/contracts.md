# 016 — Contracts and Compatibility

Source spec: [spec.md](spec.md).

## Internal module boundary (`src/test_support.rs`)

- **Symbols:** `pub(crate) struct MockHttpsServer` and `pub(crate) fn MockHttpsServer::new(handler: Arc<ResponseHandler>) -> Self`.
- **Inputs and outputs:** Signatures and behavior are unchanged (`Arc<ResponseHandler>` -> `Self`). Existing methods (`url`, `request_count`, `request_count_for_path`, `captured_requests`, `wait_for_requests`) and `Drop` semantics remain unchanged.
- **TLS construction contract:**
  - Construct `ServerConfig` using:
    ```rust
    ServerConfig::builder_with_provider(Arc::new(
        rustls::crypto::aws_lc_rs::default_provider(),
    ))
    .with_safe_default_protocol_versions()
    .expect("test TLS protocol versions should be valid")
    .with_no_client_auth()
    .with_single_cert(vec![certified.cert.der().clone()], private_key)
    .expect("test TLS configuration should be valid")
    ```
  - **Protocol versions:** Safe defaults only (via `with_safe_default_protocol_versions()`); no weakened cipher suites or protocol downgrades.
  - **Process-default `CryptoProvider` (`CRYPTO_PROVIDER_INIT`):** Under `--no-default-features --features rustls --all-targets`, Cargo feature unification may compile both `ring` (via `reqwest/rustls-tls`) and `aws_lc_rs` (via dev-dependency `rustls`) into the test binary, where `reqwest`'s rustls client can rely on an installed process-default `CryptoProvider`. Retain `CRYPTO_PROVIDER_INIT` if needed by `reqwest`'s rustls client; remove it ONLY if verified unnecessary under both `cargo test --all-targets` and `cargo test --no-default-features --features rustls --all-targets` (including HTTPS tests).
- **Error semantics:** Test-fixture setup failures continue to fail fast via `.expect(...)` with clear diagnostic messages. No new error variants or fallible API changes.

## Public API and dependency compatibility

- Zero changes to public Rust or WASM exports (`src/lib.rs`, `src/client_config.rs`, `src/cache.rs`, `src/namespace/`).
- Zero changes to `Cargo.toml` or `Cargo.lock` (the `rustls = "0.23.41"` dev-dependency constraint already provides `ServerConfig::builder_with_provider` and resolves to `0.23.49` via `Cargo.lock`).
- Zero changes to feature mutual-exclusion guarantees (`native-tls` vs `rustls` vs `wasm32`).
