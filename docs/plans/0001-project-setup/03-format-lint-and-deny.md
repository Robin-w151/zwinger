# 03: Format, lint and dependency checks

**Epic:** [0001 Project setup](README.md)
**Owner:** Claude
**Status:** Done
**Depends on:** 02
**Size:** S — four config files and an alias. Small uncertainty in choosing a licence allowlist that later GPUI dependencies won't immediately break.

## User story

As a developer of Zwinger, I want formatting, clippy and dependency/licence checks that fail on any warning, so that problems are caught on my machine and in CI rather than in review.

## Description

Add the quality gates the spec's F0 calls for: "rustfmt and clippy config with warnings as errors, cargo-deny for licences and advisories". All of them must be runnable locally with one command each, exactly as CI will run them (story 04).

1. **rustfmt.** A `rustfmt.toml` with settings that work on stable only: `edition = "2024"`, `style_edition = "2024"`, `newline_style = "Unix"`. Don't use nightly-only options such as `imports_granularity`, because they would print warnings on stable.
2. **clippy.**
   - Extend `[workspace.lints]` in the root `Cargo.toml`:
     - `clippy::all` warn (already there).
     - Selected pedantic lints that pay off in daemon code without much noise: `clippy::unwrap_used = "warn"`, `clippy::expect_used = "warn"` (tests may still use them, see below), `clippy::dbg_macro = "warn"`, `clippy::todo = "warn"`.
     - Rust lints: `rust.missing_debug_implementations = "warn"`.
     - `unsafe_code` is **not** forbidden: F6 needs libproc FFI.
   - A `clippy.toml` with `allow-unwrap-in-tests = true` and `allow-expect-in-tests = true`.
3. **Warnings as errors.** A `.cargo/config.toml` with these aliases:
   ```toml
   [alias]
   lint = "clippy --workspace --all-targets --all-features -- -D warnings"
   fmt-check = "fmt --all --check"
   ```
   `cargo lint` fails on any clippy warning or rustc warning. CI uses the same aliases, so local and CI can't drift. Don't set `RUSTFLAGS` or `build.rustflags`, because that would invalidate incremental builds between commands.
4. **cargo-deny.** A `deny.toml` (cargo-deny's current config format, `version = 2` sections):
   - `[graph] targets = ["aarch64-apple-darwin"]`, `all-features = true`.
   - `[advisories]`: deny vulnerabilities and unmaintained crates; `yanked = "deny"`; an empty `ignore` list, with a comment on how to add an entry with a reason.
   - `[licenses]`:
     - Allowlist: `MIT`, `Apache-2.0`, `Apache-2.0 WITH LLVM-exception`, `BSD-2-Clause`, `BSD-3-Clause`, `ISC`, `Zlib`, `Unicode-3.0`, `MPL-2.0` (weak copyleft, file-level; needed by common crates like `option-ext`).
     - `confidence-threshold = 0.9`.
     - Workspace crates are covered by their own licence; `private.ignore = true` skips the unpublished workspace crates.
     - A comment explains that adding a licence is a deliberate decision recorded in the commit message.
   - `[bans]`: `multiple-versions = "warn"` (GPUI's tree will have duplicates), `wildcards = "deny"` with `allow-wildcard-paths = true` for workspace path dependencies.
   - `[sources]`: `unknown-registry = "deny"`, `unknown-git = "deny"`, allow only crates.io.

With no external dependencies yet, `cargo deny check` passes trivially. That is fine: the config is what this story delivers, and the test below proves it bites.

## Acceptance criteria

- [x] Given a clean checkout, when running `cargo fmt-check`, `cargo lint` and `cargo deny check`, then all three exit 0.
- [x] Given a deliberately misformatted line (e.g. `fn  main( ){}`), when running `cargo fmt-check`, then it exits non-zero and shows the diff.
- [x] Given an unused variable added to any crate, when running `cargo lint`, then it exits non-zero (`-D warnings` turns the rustc warning into an error).
- [x] Given a `.unwrap()` added to non-test code, when running `cargo lint`, then it fails. In a `#[test]` it passes.
- [x] Given a temporary dependency with a licence not on the allowlist (any GPL-3.0-only crate from crates.io, picked at implementation time), when running `cargo deny check licenses`, then it fails. Remove it again before committing.
- [x] Given a temporary git dependency, when running `cargo deny check sources`, then it fails. Remove it again.
- [x] Given a temporary dependency on a crate version with a RUSTSEC advisory (pick one from <https://rustsec.org/advisories/> at implementation time), when running `cargo deny check advisories`, then it fails. Remove it again.
- [x] `cargo deny check` runs without config warnings (no deprecated keys).

## Technical notes

- New files: `rustfmt.toml`, `clippy.toml`, `.cargo/config.toml`, `deny.toml`. Changed: root `Cargo.toml` (`[workspace.lints]`).
- Install locally: `cargo install cargo-deny --locked`. The README (story 05) documents this.
- Docs: cargo-deny config <https://embarkstudios.github.io/cargo-deny/checks/cfg.html>; workspace lints <https://doc.rust-lang.org/cargo/reference/workspaces.html#the-lints-table>.
- If `MPL-2.0` or another allowlist entry turns out unnecessary for the eventual stack, removing it later is cheap. Starting with an allowlist that fails on the first GPUI PR would be noisy, so keep the list as above.
- Fix whatever the new lints flag in the placeholder code from story 02.
- `deny.toml` also sets `unused-allowed-license = "allow"`. Without it, cargo-deny warns about every allowlist entry no dependency uses yet.
- Gates seen failing with cargo-deny 0.22.3: licences with `phasm-core` (GPL-3.0-only), sources with `serde_json` from git, advisories with `time@=0.1.43` (RUSTSEC-2020-0071).
- Commit as `chore: add rustfmt, clippy and cargo-deny configuration`.

## Testing

- Run the acceptance-criteria checks by hand. Revert the deliberate breakages before committing. Record in the PR description that each gate was seen failing.

## Out of scope

- Running these checks in CI: story 04.
- Pre-commit hooks: not requested. CI and the aliases are enough for a single developer. They can be added later if wanted.
