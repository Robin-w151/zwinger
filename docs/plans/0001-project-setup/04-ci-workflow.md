# 04: CI workflow on macOS arm64

**Epic:** [0001 Project setup](README.md)
**Owner:** Claude
**Status:** In progress
**Depends on:** 03
**Size:** S — one workflow file using well-known actions. Small uncertainty about the first-run cache behaviour.

## User story

As the project owner, I want every pull request and every push to `main` checked automatically on a macOS arm64 machine, so that `main` always builds, passes its tests and meets the lint and licence rules on the platform Zwinger targets.

## Description

Add `.github/workflows/ci.yml` with five jobs with short, **stable names**, because `AGENTS.md` and story 07 refer to them as the PR's checks: `fmt`, `clippy`, `test`, `build`, `deny`.

- **Triggers:** `pull_request` (all branches), `push` to `main`, and `workflow_dispatch` for manual reruns.
- **Concurrency:** `group: ci-${{ github.ref }}`, `cancel-in-progress: ${{ github.event_name == 'pull_request' }}` (pushes to `main` are never cancelled), so a new push cancels the old run and saves macOS minutes.
- **Permissions:** `contents: read` at workflow level. No secrets are used.
- **Runner:** `fmt`, `clippy`, `test` and `build` run on `macos-latest` (arm64; decided, don't pin a versioned label). Each job prints `sw_vers` and `uname -m` in a first step, so the log shows the OS and architecture.
- **deny** runs on `ubuntu-latest`: it only inspects `Cargo.lock` and metadata, and `deny.toml` already restricts the graph to `aarch64-apple-darwin`.
- **Toolchain:** each job runs `rustup toolchain install` with no arguments, which installs whatever `rust-toolchain.toml` pins (recent rustup no longer installs it implicitly), then `rustc -Vv`. Using `dtolnay/rust-toolchain` with a hard-coded version would duplicate the pin.
- **Cache:** `Swatinem/rust-cache@v2` in `clippy`, `test` and `build`, keyed per job. `fmt` needs no cache.
- **Job steps:**
  - `fmt`: `cargo fmt-check`
  - `clippy`: `cargo lint`
  - `test`: `cargo test --workspace --all-targets --locked`, then `cargo test --workspace --doc --locked`
  - `build`: `cargo build --workspace --release --locked`
  - `deny`: install with `taiki-e/install-action@v2` (`tool: cargo-deny`), then `cargo deny check`. Not `EmbarkStudios/cargo-deny-action`: it is a Docker action, which would bind the job to Linux forever and hide the installed version.
- **Env:** `CARGO_TERM_COLOR: always`, `RUST_BACKTRACE: 1`, `CARGO_INCREMENTAL: 0` (CI builds from scratch, so incremental only costs time).
- **Action pinning:** `actions/checkout@v4` or newer, and the others, by major tag. Note in a comment that pinning by commit SHA (with Dependabot updates) is a later option.
- Add `.github/dependabot.yml` for `github-actions` (monthly) and `cargo` (monthly, grouped), so action and dependency updates arrive as PRs that go through the same checks. Optional but cheap. Keep it only if you agree in review.

## Acceptance criteria

- [ ] Given the epic PR is opened, when CI runs, then the five jobs `fmt`, `clippy`, `test`, `build`, `deny` appear as separate checks and all pass.
- [ ] Given the logs of the macOS jobs, then `uname -m` prints `arm64` and `rustc -Vv` shows the version pinned in `rust-toolchain.toml`.
- [ ] Given a commit that breaks formatting (pushed temporarily to the PR branch), when CI runs, then `fmt` fails and the other jobs are unaffected. The same holds for a clippy warning (`clippy` fails) and a failing test (`test` fails). Revert the commits afterwards (or do this on a throwaway branch).
- [ ] Given two quick pushes to the PR branch, then the first run is cancelled.
- [ ] Given a second run without changes to `Cargo.lock`, then `rust-cache` reports a cache hit in `clippy`, `test` and `build`.
- [ ] The workflow has `permissions: contents: read` and uses no secrets.

## Technical notes

- New files: `.github/workflows/ci.yml`, optional `.github/dependabot.yml`.
- Pushing workflow files needs the `workflow` scope on the human's `gh` token (story 01, step 1). If Claude pushes from a session without it, the push is rejected. Ask the user to push, or to refresh the scope.
- Runner images: <https://github.com/actions/runner-images#available-images>.
- Commit as `ci: add GitHub Actions workflow for fmt, clippy, test, build and deny`.

## Testing

- Open the epic PR as a draft once stories 02–04 are committed and watch the run (`gh pr checks --watch`).
- Do the deliberate-failure checks on a throwaway branch `ci-smoke` off the PR branch, open a draft PR from it, then close the PR and delete the branch.

## Out of scope

- Making the checks required by a ruleset: decided against. `main` only enforces signed commits (story 06).
- Release builds, signing, notarization, uploading artifacts: F4.
- A macOS 27 SDK requirement: not needed until F4 or F9.
