# Cargo.toml â€” Rust library crate
[package]
name = "my-library"
version = "0.1.0"
edition = "2021"
authors = ["Jane Sample <jane@example.com>"]
description = "A sample Rust library crate for testing"
license = "MIT OR Apache-2.0"
repository = "https://github.com/example/my-library"
documentation = "https://docs.rs/my-library"
readme = "README.md"
keywords = ["sample", "library", "testing"]
categories = ["development-tools"]
rust-version = "1.70"

# Runtime dependencies
[dependencies]
serde = { version = "1", features = ["derive"] }
serde_json = "1"
thiserror = "1"
log = "0.4"

# Optional dependencies (enabled via feature flags)
[dependencies.tokio]
version = "1"
features = ["full"]
optional = true

# Development-only dependencies
[dev-dependencies]
criterion = { version = "0.5", features = ["html_reports"] }
proptest = "1"
pretty_assertions = "1"

# Build-time dependencies
[build-dependencies]
cc = "1"

[features]
# Default features enabled when no features are specified
default = []
async = ["tokio"]
full = ["async"]

[lib]
name = "my_library"
crate-type = ["lib", "cdylib"]

[[bench]]
name = "throughput"
harness = false

[[bench]]
name = "latency"
harness = false

[profile.release]
opt-level = 3
lto = true
codegen-units = 1
strip = "symbols"

[profile.dev]
opt-level = 0
debug = true
