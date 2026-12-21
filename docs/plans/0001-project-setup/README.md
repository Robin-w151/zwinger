# Epic 0001: Project setup

**Status:** In progress
**Created:** 2026-11-23

## Summary

Feature F0 from [the product spec](../../spec.md#feature-breakdown): turn the empty `zwinger` repository into a Rust project that every later feature (F1–F15) can build on. That means a GitHub repository whose `main` only accepts signed commits, one Cargo workspace with the seven planned crates as empty shells plus `bundle/`, a pinned stable toolchain, rustfmt, clippy and cargo-deny checks with warnings as errors, a GitHub Actions pipeline on a macOS arm64 runner, and the README, licence and agent instructions. No product behaviour is built here. The point is that from F1 on, every change is formatted, linted, licence-checked and tested automatically, and an agent picking up a story knows the conventions without being told.

## Goals

1. A GitHub repository `zwinger` holds the code. `main` only accepts commits with a verified signature. This is the only rule GitHub enforces on it.
2. `cargo build --workspace` builds one workspace with the crates `core`, `sbx`, `api`, `agents` (libs) and `daemon`, `cli`, `app` (bins), plus a `bundle/` directory, using the toolchain pinned in `rust-toolchain.toml`.
3. `cargo fmt-check`, `cargo lint` (clippy with `-D warnings`) and `cargo deny check` pass locally and fail on any formatting issue, clippy warning, disallowed licence or known advisory.
4. GitHub Actions runs fmt, clippy, test, build and deny on every pull request and every push to `main`, on a macOS arm64 runner (deny may run on Linux, see Proposed approach).
5. The README explains what Zwinger is and how to build and check it. A licence file is present. `AGENTS.md`, imported by `CLAUDE.md`, gives coding agents the project's commands, layout, code style, and branch and commit rules.

## Non-goals

- Any domain types, sbx calls, daemon, IPC or GUI code (F1 onwards). Crates contain only a placeholder `lib.rs` or `main.rs`.
- Adding GPUI, gpui-kit or other heavy dependencies (F9). The `app` crate stays dependency-free here.
- The app bundle, signing, notarization and LaunchAgent (F4). `bundle/` is created only as a placeholder.
- Release builds, artifacts, versioning or publishing to crates.io or Homebrew.
- Migrating from `sbx-rc.sh` (done by hand, per the spec).

## Background & context

- The repository is a fresh `git init` on branch `main` with **no commits and no remote**. Its only content is the untracked `docs/spec.md` (product spec, 22 Nov 2026) and this plan.
- The spec fixes the following:
  - Rust, one Cargo workspace, stable toolchain.
  - macOS 27 on Apple silicon only.
  - A crate layout of `core`, `sbx`, `api`, `daemon`, `cli`, `app`, `agents` and `bundle/`.
  - The binary names `zwinger` (CLI) and `zwingerd` (daemon).
  - Single user, personal use, no distribution beyond a signed personal build.
- Decisions taken on 2026-11-23: **MIT** licence, **public** GitHub repository, toolchain pinned to the **newest stable** Rust release at implementation time.
- Local tools on the dev Mac: `rustc 1.99.1` via rustup (may be older than the newest stable), `cargo`, `gh` (Homebrew). `cargo-deny` is **not installed yet**.
- Later features add heavy dependency trees: GPUI and gpui-component (Apache-2.0), alacritty_terminal, rusqlite and others. The cargo-deny licence allowlist must allow them, so it is chosen with that in mind now.

## Proposed approach

- **Repository and branches.** The human sets up SSH commit signing, creates the GitHub repo and pushes a signed initial commit holding `docs/` to `main` (story 01). All further work happens on the feature branch `feat/project-setup` and goes in through one pull request. The human then adds a repository ruleset on `main` with a single rule, required signatures (story 06). A ruleset is used rather than classic branch protection because it can be created and inspected with `gh api`. Squash merges made by GitHub are signed by GitHub, so merging PRs keeps working. Pull requests, green CI and linear history are conventions written in `AGENTS.md`, not enforced rules. Squash-merging the epic's own PR in the final checkpoint checks that the merge commit is verified.
- **Workspace layout.** Crates live under `crates/<dir>` (`crates/core`, `crates/sbx`, …). Package names are prefixed: `zwinger-core`, `zwinger-sbx`, `zwinger-api`, `zwinger-agents`, `zwinger-app`; the bins are packages `zwingerd` and `zwinger`. **Why prefixes:** a crate named plain `core` shadows Rust's built-in `core` crate and breaks `core::…` paths and macros, and `api` or `sbx` are too generic for dependency output. The directory names keep the spec's short names. The root `Cargo.toml` is a virtual manifest with `[workspace.package]` holding shared metadata, edition 2024, `rust-version`, licence and `publish = false`; `[workspace.dependencies]` for later features; and `[workspace.lints]`.
- **Toolchain.** `rust-toolchain.toml` pins the exact newest stable release at implementation time (looked up with `rustup update stable && rustc +stable --version`; `1.99.1` is installed locally today but may not be newest) with the `rustfmt` and `clippy` components and the `aarch64-apple-darwin` target. Bumping it later is a one-line PR.
- **Lints.**
  - `[workspace.lints]` sets clippy `all` to warn; every crate opts in with `[lints] workspace = true`.
  - "Warnings as errors" is applied at check time by the cargo alias `cargo lint` (`clippy --workspace --all-targets --all-features -- -D warnings`) in `.cargo/config.toml`, and by CI.
  - Global `RUSTFLAGS=-Dwarnings` is deliberately not used: it would break incremental builds whenever the flag differs between commands.
  - `rustfmt.toml` and `clippy.toml` hold the few settings that differ from the defaults.
- **cargo-deny.**
  - `deny.toml` checks advisories (deny vulnerable and unmaintained crates), licences (an allowlist of permissive licences that covers the expected GPUI stack), bans (warn on duplicate versions, deny wildcard versions) and sources (crates.io only).
  - `targets = ["aarch64-apple-darwin"]`, so Linux-only and Windows-only dependencies don't trigger findings.
- **CI.**
  - Workflow `.github/workflows/ci.yml`: jobs `fmt`, `clippy`, `test` and `build` on a macOS arm64 runner, with the toolchain installed from `rust-toolchain.toml` and caching via `Swatinem/rust-cache`.
  - The checks aren't required by a rule. Merging only with green CI is a convention in `AGENTS.md`.
  - `deny` runs on `ubuntu-latest`: it only reads metadata, and Linux runners start faster than macOS runners (the repo is public, so minutes are free either way). cargo-deny is installed with `taiki-e/install-action`, because `EmbarkStudios/cargo-deny-action` is a Docker action and Docker actions don't run on macOS runners.
- **Docs.**
  - `README.md` for humans and `LICENSE` with the MIT licence.
  - `AGENTS.md` as the single source of agent instructions. `CLAUDE.md` contains just `@AGENTS.md`, so Claude Code and other agents read the same rules.

Alternatives considered:

- `cargo-make` or `just` as a task runner: rejected for now, because two cargo aliases (`lint`, `fmt-check`) plus plain cargo commands cover everything without another tool. F4 may add one for bundling.
- `[workspace.lints]` with `warnings = "deny"` in `Cargo.toml`: rejected, because it turns every warning into a build error while iterating locally, which slows down normal development. Making warnings errors only at check time gives the same guarantee at the PR boundary.

## Stories

| #   | Story                                                                     | Owner  | Size | Depends on | Status      |
| --- | ------------------------------------------------------------------------- | ------ | ---- | ---------- | ----------- |
| 01  | [Create GitHub repo and initial commit](01-create-github-repo.md)         | Human  | S    | –          | Done        |
| 02  | [Cargo workspace and toolchain](02-cargo-workspace-and-toolchain.md)      | Claude | S    | 01         | Done        |
| 03  | [Format, lint and dependency checks](03-format-lint-and-deny.md)          | Claude | S    | 02         | Done        |
| 04  | [CI workflow on macOS arm64](04-ci-workflow.md)                           | Claude | S    | 03         | Todo        |
| 05  | [README, licence and agent instructions](05-readme-licence-agent-docs.md) | Claude | S    | 03         | Todo        |
| 06  | [Branch rules on main](06-branch-rules-on-main.md)                        | Human  | S    | 01         | Todo        |
| 07  | [Final review and test](07-final-review-and-test.md)                      | Human  | S    | 04, 05, 06 | Todo        |

**Size overview:** 7×S. Claude: 4×S. Human: 3×S. No large risks: CI runs on `macos-latest` (decided), and the public repo makes CI minutes and rulesets free.

## Story order

```mermaid
flowchart LR
  S01["01 Create GitHub repo and initial commit - S"] --> S02["02 Cargo workspace and toolchain - S"]
  S01 --> S06["06 Branch rules on main - S"]
  S02 --> S03["03 Format, lint and dependency checks - S"]
  S03 --> S04["04 CI workflow on macOS arm64 - S"]
  S03 --> S05["05 README, licence and agent instructions - S"]
  S04 --> S07["07 Final review and test - S"]
  S05 --> S07
  S06 --> S07
  classDef claude fill:#e8f0fe,stroke:#4a6fd1,color:#1a1a1a
  classDef human fill:#fff4e5,stroke:#d18a00,color:#1a1a1a
  class S02,S03,S04,S05 claude
  class S01,S06,S07 human
  click S01 "./01-create-github-repo.md"
  click S02 "./02-cargo-workspace-and-toolchain.md"
  click S03 "./03-format-lint-and-deny.md"
  click S04 "./04-ci-workflow.md"
  click S05 "./05-readme-licence-agent-docs.md"
  click S06 "./06-branch-rules-on-main.md"
  click S07 "./07-final-review-and-test.md"
```

## Risks & open questions

- **Decided: MIT licence, public repo** (2026-11-23). A public repo makes `docs/spec.md` and all plans public from the first push. Rulesets and macOS CI minutes are free.
- **Decided: CI runs on `macos-latest`** (2026-11-23). It is arm64 but may lag behind the newest macOS. F0 builds nothing macOS-version-specific. F4 (signing) and F9 (GPUI, Metal) may need the macOS 27 SDK; revisit the label there. Story 04 logs what `sw_vers` reports.
- **Decided: `main` only enforces signed commits** (2026-11-23). GitHub doesn't require PRs or green CI and doesn't block force pushes or deletion of `main`, so a signed direct push or a force push is technically possible. `AGENTS.md` forbids both, and squash-only merging (story 01) keeps PR history linear. If agents ever push to `main` against the rules, add rules to the ruleset.
- **Crate package names differ from the spec's short names** (`zwinger-core` instead of `core`), because `core` collides with Rust's built-in crate. Directories keep the short names. Confirm during review.
- **Licence allowlist vs. future dependencies.** GPUI's transitive dependencies may bring licences not on the list (e.g. `MPL-2.0`, `Unicode-3.0`, `BSL-1.0`, `CDLA-Permissive-2.0`). Each addition is a deliberate decision in a later feature; `deny.toml` documents how.

## Assumptions

- GitHub (github.com) under your personal account, repository name `zwinger`.
- Toolchain: decided to pin the newest stable release at implementation time (story 02 records which one).
- Edition 2024, Cargo resolver 3.
- One PR for the whole epic from branch `feat/project-setup` (feature branches are named `feat/<epic-name>`). Stories 02–05 are separate commits on it.
- Commit message style: Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`, `ci:`). This is a suggestion recorded in `AGENTS.md`; change it in review if you prefer something else.

## Definition of done

- All stories done, including the final human checkpoint ([07 Final review and test](07-final-review-and-test.md)) passed and signed off by the user.
- The epic PR is squash-merged into `main` with all checks green, and every commit on `main` shows as Verified.
- On a fresh clone, `cargo build --workspace`, `cargo test --workspace`, `cargo fmt-check`, `cargo lint` and `cargo deny check` succeed with no warnings.
- CI is green on `main` after the merge.
