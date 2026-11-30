# 02: Cargo workspace and toolchain

**Epic:** [0001 Project setup](README.md)
**Owner:** Claude
**Status:** Todo
**Depends on:** 01
**Size:** S — about 20 small boilerplate files following standard Cargo patterns, no logic. The only subtlety is crate naming.

## User story

As a developer of Zwinger, I want one Cargo workspace with all the planned crates already in place and a pinned toolchain, so that F1 and later features only fill in crates instead of restructuring the project.

## Description

Create the workspace skeleton the spec's crate layout describes, on the branch `feat/project-setup` (created from `main` after story 01).

Crates (directory → package name → kind):

| Directory       | Package          | Kind              | Purpose (from spec, filled in later)                           |
| --------------- | ---------------- | ----------------- | -------------------------------------------------------------- |
| `crates/core`   | `zwinger-core`   | lib               | Domain types, status model, registry and settings storage (F1) |
| `crates/sbx`    | `zwinger-sbx`    | lib               | sbx adapter trait, real implementation, fake (F1, F2)          |
| `crates/api`    | `zwinger-api`    | lib               | API types, JSON-RPC client (F3)                                |
| `crates/agents` | `zwinger-agents` | lib               | Agent driver trait and drivers, screen parsers (F5, F6, F14)   |
| `crates/daemon` | `zwingerd`       | bin `zwingerd`    | IPC server, supervisor, collectors (F3, F5, F6)                |
| `crates/cli`    | `zwinger`        | bin `zwinger`     | clap commands (F8)                                             |
| `crates/app`    | `zwinger-app`    | bin `zwinger-app` | gpui-kit control app (F9)                                      |
| `bundle/`       | –                | files             | Info.plist, LaunchAgent plist, scripts (F4)                    |

**Why prefixed package names:**

- A package named `core` would produce the crate `core`, which shadows Rust's built-in `core` crate and breaks `core::…` paths in every dependent crate, including macro expansions from serde and thiserror.
- `api` and `sbx` are prefixed too, for consistency and readable `cargo tree` output.
- The directory names keep the spec's short names.

Content:

- Each lib has a `src/lib.rs` with a crate-level doc comment (`//! …`) stating its purpose and the feature that fills it. Nothing else, except that `zwinger-core` gets one trivial unit test, so `cargo test` runs at least one test and proves the harness works in CI.
- Each bin has a `src/main.rs` that prints `<name> <version>` from `env!("CARGO_PKG_VERSION")`, so the build produces runnable binaries.
- No dependencies between crates yet and no external dependencies. F1 adds the wiring.
- `bundle/README.md` explains that F4 fills the directory, so git tracks it.

## Acceptance criteria

- [ ] Given a fresh clone, when running `cargo build --workspace`, then all seven crates build with no warnings.
- [ ] Given the build, when running `./target/debug/zwinger` and `./target/debug/zwingerd`, then each prints its name and `0.1.0`.
- [ ] Given `cargo test --workspace`, then at least one test runs and all pass.
- [ ] Given `rust-toolchain.toml`, when running `rustup show active-toolchain` in the repo, then it reports the pinned version and `(overridden by '…/rust-toolchain.toml')`.
- [ ] Given `cargo metadata --no-deps --format-version 1`, then every package has `edition = "2024"`, `publish = false` (empty `publish` list) and the shared `rust-version`, `license` and `repository` values from `[workspace.package]`.
- [ ] No crate is named `core`, `std` or `alloc`.
- [ ] `.gitignore` excludes `/target` and `.DS_Store`. `Cargo.lock` is committed, because the workspace contains binaries.

## Technical notes

- Root `Cargo.toml` (virtual manifest):

  ```toml
  [workspace]
  resolver = "3"
  members = ["crates/*"]

  [workspace.package]
  version = "0.1.0"
  edition = "2024"
  rust-version = "<MAJOR.MINOR>" # match rust-toolchain.toml
  license = "MIT"
  repository = "https://github.com/<OWNER>/zwinger"
  publish = false

  [workspace.dependencies]
  # Filled from F1 on; internal crates are added here as path dependencies.

  [workspace.lints.clippy]
  all = { level = "warn", priority = -1 }
  ```

  Each crate's `Cargo.toml` uses `version.workspace = true` (likewise for edition, rust-version, license, repository and publish), and `[lints] workspace = true`. Story 03 extends the lints. The `[lints]` opt-in must already be present here, so story 03 only touches the root manifest.

- Bin crates set an explicit target name: `[[bin]] name = "zwingerd" path = "src/main.rs"`, and the same for the others.
- `rust-toolchain.toml`:
  ```toml
  [toolchain]
  channel = "<X.Y.Z>"  # exact newest stable at implementation time
  components = ["rustfmt", "clippy"]
  targets = ["aarch64-apple-darwin"]
  profile = "minimal"
  ```
- Toolchain: find the newest stable with `rustup update stable && rustc +stable --version` and pin that exact version (not the `stable` channel name, so builds stay reproducible). Note the version in the commit message.
- Set `[profile.release]` now, so the bundle builds in F4 are predictable: `lto = "thin"`, `codegen-units = 1`, `strip = "debuginfo"`. This supports the spec's memory goal for the daemon (below 30 MB).
- Follow the spec's naming: CLI binary `zwinger`, daemon `zwingerd`.
- Commit as `chore: add cargo workspace with empty crates and pinned toolchain`.

## Testing

- Run `cargo build --workspace`, `cargo test --workspace`, and both binaries by hand.
- Run `cargo metadata` to check the inherited fields.

## Out of scope

- rustfmt, clippy and cargo-deny configuration, and the `cargo lint` alias: story 03.
- Any real dependency or inter-crate wiring: F1.
- The README content: story 05 (this story doesn't create a README).
