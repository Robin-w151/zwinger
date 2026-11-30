# 07: Final review and test

**Epic:** [0001 Project setup](README.md)
**Owner:** Human
**Status:** Todo
**Depends on:** 04, 05, 06
**Size:** S — one PR of config and docs, no product logic. The tests are commands and a few deliberate failures.

## User story

As the owner of this project, I want to review and test all changes of epic 0001 before it is marked done, so that nothing ships that I haven't seen working.

## Description

This is the final gate of the epic: review the code changes of all stories, then test the whole setup end to end against the epic goals and every story's acceptance criteria. Squash-merging the epic PR and checking that the merge commit is signed is part of the test.

### Runbook

#### Prerequisites

- [ ] Stories 01–06 are Done.
- [ ] Branch `feat/project-setup`, with its PR open against `main` (`gh pr view --web`).
- [ ] rustup and `cargo-deny` installed locally (`cargo install cargo-deny --locked`), plus `gh`.
- [ ] A Mac on Apple silicon (your dev Mac).

#### 1. Review the changes

```sh
cd <REPO_DIR>
git fetch origin
git diff origin/main...origin/feat/project-setup --stat
```

- `<REPO_DIR>`: your local `zwinger` repository.

| Story                                 | Main files changed                                                                                                              | Look closely at                                                                                                                                                                    |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 02 Cargo workspace and toolchain      | `Cargo.toml`, `Cargo.lock`, `rust-toolchain.toml`, `crates/*/Cargo.toml`, `crates/*/src/*.rs`, `bundle/README.md`, `.gitignore` | Package names (`zwinger-core` etc.: do you accept the prefix?), the pinned version, `[workspace.package]` metadata, the release profile.                                           |
| 03 Format, lint and dependency checks | `rustfmt.toml`, `clippy.toml`, `.cargo/config.toml`, `deny.toml`, `Cargo.toml` `[workspace.lints]`                              | The licence allowlist (anything you don't want, e.g. `MPL-2.0`?), the chosen clippy lints, that no `RUSTFLAGS` are set globally.                                                   |
| 04 CI workflow                        | `.github/workflows/ci.yml`, `.github/dependabot.yml`                                                                            | Triggers, `permissions: contents: read`, no secrets, `macos-latest` for the macOS jobs, whether to keep Dependabot.                                                                |
| 05 README, licence, agent docs        | `README.md`, `AGENTS.md`, `CLAUDE.md`, `LICENSE`                                                                                | MIT text and copyright holder, the code-style, branch and commit rules in `AGENTS.md` (do they match how you want agents to work?), and that nothing is overclaimed in the README. |
| 01, 06 (manual)                       | GitHub settings, your git config                                                                                                | Signing config (`gpg.format ssh`, `commit.gpgsign true`), squash-only merging, the `protect-main` ruleset (only `required_signatures`), your signing key on GitHub.                |

#### 2. Set up a test environment (fresh clone)

1. **Clone the branch into a temp directory**
   ```sh
   rm -rf /tmp/zwinger-review
   git clone --branch feat/project-setup https://github.com/<OWNER>/zwinger /tmp/zwinger-review
   cd /tmp/zwinger-review
   ```

   - `<OWNER>`: your GitHub user name.
     **Expected:** the clone succeeds.
2. **Let rustup pick up the pinned toolchain**
   ```sh
   rustup toolchain install
   rustup show active-toolchain
   ```
   **Expected:** the version from `rust-toolchain.toml`, "overridden by …/rust-toolchain.toml".

#### 3. Run automated checks

```sh
cargo build --workspace
cargo test --workspace
cargo fmt-check
cargo lint
cargo deny check
./target/debug/zwinger; ./target/debug/zwingerd; ./target/debug/zwinger-app
gh pr checks <PR_NUMBER>
```

**Expected:**

- Every command exits 0 with no warnings, and at least one test runs.
- Each binary prints its name and `0.1.0`.
- All five checks (`fmt`, `clippy`, `test`, `build`, `deny`) are green on the PR.

#### 4. Manual test cases

| #   | Covers                                      | Steps                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Expected                                                                                                                                                                                                                                                                                      | Result |
| --- | ------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| T1  | Goal 2, 02 AC1–AC2, AC5–AC7                 | Compare `rust-toolchain.toml` with the newest stable on the Rust release notes, then in `/tmp/zwinger-review`: `cargo metadata --no-deps --format-version 1 \| jq '.packages[] \| {name, edition, rust_version, license, publish}'`, then `git ls-files Cargo.lock && grep -E '^/target$\|^\.DS_Store$' .gitignore`                                                                                                                                                                                                     | The pinned version is the newest stable as of story 02. Seven packages, all edition 2024, licence `MIT`, same rust_version and licence, `publish: []`. None named `core`/`api`/`sbx` unprefixed. `Cargo.lock` is tracked and both ignore lines are found.                                     |        |
| T2  | Goal 3, 03 AC2                              | Change `fn main()` to `fn  main( )` in `crates/cli/src/main.rs`, run `cargo fmt-check`, then `git checkout .`                                                                                                                                                                                                                                                                                                                                                                                                           | Non-zero exit with a diff.                                                                                                                                                                                                                                                                    |        |
| T3  | Goal 3, 03 AC3–AC4                          | Add `let x = 1;` and `Some(1).unwrap();` to a non-test fn in `crates/core/src/lib.rs`, and `Some(1).unwrap();` inside its existing `#[test]`. Run `cargo lint`, then `git checkout .`                                                                                                                                                                                                                                                                                                                                   | Fails, naming `unused_variables` and `clippy::unwrap_used` for the non-test fn only. No error for the line in the test.                                                                                                                                                                       |        |
| T4  | Goal 3, 03 AC5–AC7                          | One at a time, each followed by `git checkout . && git clean -fd`: (a) add a GPL-3.0-only crate with `cargo add <GPL_CRATE> -p zwinger-core` and run `cargo deny check licenses`; (b) add a git dependency (`cargo add --git https://github.com/serde-rs/json serde_json -p zwinger-core`) and run `cargo deny check sources`; (c) add a crate version with a RUSTSEC advisory (`cargo add <CRATE>@<VULNERABLE_VERSION> -p zwinger-core`, from <https://rustsec.org/advisories/>) and run `cargo deny check advisories` | (a) fails on the licence, (b) fails on the unknown git source, (c) fails naming the RUSTSEC id.                                                                                                                                                                                               |        |
| T5  | Goal 4, 04 AC2–AC5                          | Push a branch `ci-smoke` off the epic branch with one misformatted line and one failing test (`assert!(false)` in a test), open a draft PR, then push a second commit within a few seconds and wait for CI. Close the PR and delete the branch (`gh pr close <N> --delete-branch`). Then re-run the epic PR's last run (`gh run rerun <RUN_ID>`)                                                                                                                                                                        | The first `ci-smoke` run shows "cancelled". In the second, `fmt` and `test` fail, and `clippy`, `build` and `deny` pass (unless the change triggers them too). The logs show `arm64` and the pinned rustc. In the re-run, `rust-cache` logs "Cache restored" in `clippy`, `test` and `build`. |        |
| T6  | Goal 1, 06 AC1                              | `git switch main && git pull && git commit --allow-empty --no-gpg-sign -m "test: unsigned push" && git push origin main`, then `git reset --hard origin/main`                                                                                                                                                                                                                                                                                                                                                           | Push rejected with GH013, "Commits must have verified signatures".                                                                                                                                                                                                                            |        |
| T7  | Goal 1, 06 AC2                              | `gh api repos/<OWNER>/zwinger/rules/branches/main --jq '.[].type'`                                                                                                                                                                                                                                                                                                                                                                                                                                                      | Prints only `required_signatures`.                                                                                                                                                                                                                                                            |        |
| T8  | Goal 5, 05 AC1                              | Follow only the README's build-and-check section in `/tmp/zwinger-review`                                                                                                                                                                                                                                                                                                                                                                                                                                               | Every command in it works as written.                                                                                                                                                                                                                                                         |        |
| T9  | Goal 5, 05 AC3–AC4                          | Start `claude` in `/tmp/zwinger-review`, run `/memory`, then ask "what commit message style and branch names does this project use?"                                                                                                                                                                                                                                                                                                                                                                                    | `/memory` shows `CLAUDE.md` importing `AGENTS.md`, and the answer matches `AGENTS.md`.                                                                                                                                                                                                        |        |
| T10 | 05 AC2                                      | Compare `LICENSE`, the README licence section and `Cargo.toml` `license`                                                                                                                                                                                                                                                                                                                                                                                                                                                | All say MIT, and `cargo deny check licenses` passes.                                                                                                                                                                                                                                          |        |
| T11 | Goal 1, Goal 4, 01 AC2, 06 AC3 (end to end) | Once all five checks are green, squash-merge the epic PR in the GitHub UI (or `gh pr merge <PR_NUMBER> --squash --delete-branch`), then watch the `push` run on `main` and run `gh api 'repos/<OWNER>/zwinger/commits?sha=main' --jq '.[] \| {sha: .sha[0:7], verified: .commit.verification.verified}'`                                                                                                                                                                                                                | The merge succeeds. `main` has two commits (the initial one and the squash), both `verified: true`. CI on `main` is green. The branch is deleted.                                                                                                                                             |        |

#### 5. Outcome

- **Pass:** T11 already merged the PR.
  - Locally: `cd <REPO_DIR> && git switch main && git pull && git branch -D feat/project-setup` (`-D`, because git doesn't see a squash-merged branch as merged).
  - Set this story's and the epic's Status to Done in a small follow-up PR, or ask Claude to do it.
  - Delete `/tmp/zwinger-review`.
- **Fail:** don't merge (skip T11). Write each problem under Findings below (test #, what happened, what you expected). Hand back to Claude, who turns the findings into fix stories numbered before this checkpoint, or a follow-up epic. Then repeat this story.

#### Troubleshooting

- **`cargo deny: command not found`** → `cargo install cargo-deny --locked`.
- **`rustup toolchain install` says "no toolchain specified"** → rustup is too old to read `rust-toolchain.toml` with this command. Run `rustup self update`.
- **The merge is rejected with "Commits must have verified signatures"** → the commit wasn't created by GitHub (e.g. a local merge pushed to `main`). Merge in the GitHub UI or with `gh pr merge --squash`, because GitHub signs those commits.
- **T6 push succeeds** → the ruleset isn't active, doesn't target `main` or lacks `required_signatures`. Check `Settings → Rules → Rulesets → protect-main`. Revert the pushed commit with a PR (`git revert`), not with a force push.

## Findings

- (filled in by the user during review and testing)

## Acceptance criteria

- [ ] Code changes of all stories reviewed; no open concerns (or concerns recorded as findings).
- [ ] Automated checks pass locally on a fresh clone and in CI.
- [ ] Every manual test case passes, covering every epic goal and every story's acceptance criteria.
- [ ] User signs off; epic Status set to Done.

## Out of scope

- Fixing problems found here. They become new stories.
