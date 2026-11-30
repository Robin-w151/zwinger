# 05: README, licence and agent instructions

**Epic:** [0001 Project setup](README.md)
**Owner:** Claude
**Status:** Todo
**Depends on:** 03
**Size:** S — three to four documentation files. The content is known from the spec and stories 02–04; the licence is MIT (decided).

## User story

As the project owner, and as a coding agent picking up a later story, I want a README, a licence and agent instructions in the repo, so that anyone (human or agent) can build, check and contribute to Zwinger the same way without being told.

## Description

Write the following files.

1. **`README.md`** for humans:
   - One-paragraph description of Zwinger, adapted from the spec's intro, with a link to `docs/spec.md`.
   - A status line: "Early development, nothing usable yet; see `docs/plans/`".
   - Requirements: macOS 27 on Apple silicon, rustup (the toolchain installs itself from `rust-toolchain.toml`), Docker sbx (needed from F2 on), `cargo install cargo-deny --locked`.
   - Build and check commands, exactly as CI runs them:
     ```sh
     cargo build --workspace
     cargo test --workspace
     cargo fmt-check
     cargo lint
     cargo deny check
     ```
   - Repository layout: a table of `crates/*` and `bundle/` with one line each and the spec feature that fills it (from story 02).
   - Binary names `zwinger` and `zwingerd`, and the app.
   - Licence section.
2. **`LICENSE`** with the standard MIT text, copyright `2026 Robin Wunderbaldinger`. `[workspace.package] license = "MIT"` (set in story 02) must match.
3. **`AGENTS.md`**, the single source of truth for coding agents. Keep it short and imperative. Sections:
   - **Project**: one sentence and a link to `docs/spec.md`.
   - **Commands**: the five commands above, plus "run `cargo fmt-check`, `cargo lint` and `cargo test --workspace` before every commit; all must pass".
   - **Layout**: crates and package names. Explain why packages are prefixed (`zwinger-core` and not `core`). Where new code goes.
   - **Rules from the spec**:
     - Only the `sbx` crate calls the sbx CLI.
     - External commands are built from argument lists, never from shell strings containing user input.
     - Every external call has a timeout.
     - The daemon never stores secrets.
     - Tests use the fake sbx adapter, never real sandboxes.
     - New dependencies go in `[workspace.dependencies]`, and `cargo deny check` must pass.
     - Don't add `unwrap`/`expect` outside tests.
     - `unsafe` only in clearly scoped FFI modules (libproc, F6), with a `// SAFETY:` comment.
   - **Code style**:
     - Keep files and functions small and focused (clean code). Split a file when it grows several responsibilities, and extract a function when it needs a comment to explain its parts.
     - Group code by feature, not by technical layer: inside a crate, one module per feature (e.g. `sbx/src/lifecycle/`, `daemon/src/supervisor/`), not shared `types.rs`, `utils.rs` or `handlers.rs` files collecting everything.
     - GPUI code (`crates/app`, F9 on): build the UI from many small components, each in its own file and owning its own state and rendering. Don't let windows or views grow into a few large files.
   - **Git and branches**:
     - GitHub only enforces signed commits on `main`. The rest is up to you: change `main` only through a PR, merge only when all five CI checks are green, and always squash-merge.
     - Branch names: `feat/<epic-name>`, the epic directory name without its number (`feat/project-setup` for `docs/plans/0001-project-setup`). One branch and one PR per epic.
     - Commit with signing on. Never pass `--no-gpg-sign` or turn off `commit.gpgsign`. If signing fails, stop and ask the user.
     - Commit messages in Conventional Commits style (`feat:`, `fix:`, `docs:`, `chore:`, `ci:`, `refactor:`, `test:`).
     - Never force-push to `main`. Never commit secrets, `.env` files or signing material.
   - **Plans**: features are planned in `docs/plans/NNNN-<name>/` (epic README plus numbered stories). Update a story's Status when you work on it.
4. **`CLAUDE.md`**: a one-line file containing `@AGENTS.md`, so Claude Code loads the same instructions and nothing drifts. Add a short "Claude-specific" section below it only if something applies to Claude alone. Nothing does yet.

## Acceptance criteria

- [ ] Given a fresh clone and only the README, when following its build-and-check section, then all commands succeed. They are the same commands CI runs, defined in story 03/04.
- [ ] Given the MIT decision, then `LICENSE`, the README's licence section and `[workspace.package] license = "MIT"` agree, and `cargo deny check` passes.
- [ ] Given `AGENTS.md`, then it contains the Commands, Layout, Rules, Code style, Git and Plans sections above, and every command in it works.
- [ ] Given Claude Code started in the repo, when asked "what are this project's commit rules?", then it answers from `AGENTS.md`. This shows that `CLAUDE.md` imports it.
- [ ] No document contains a placeholder (`<OWNER>`, `TODO`) except clearly marked open decisions.

## Technical notes

- New files: `README.md`, `AGENTS.md`, `CLAUDE.md`, `LICENSE`.
- Claude Code's `@path` import syntax in CLAUDE.md: <https://docs.claude.com/en/docs/claude-code/memory>.
- Keep `AGENTS.md` under about 100 lines. Agents read it in every session, so every line costs context.
- Commit as `docs: add README, licence and agent instructions`.

## Testing

- Follow the README on a fresh clone in a temp directory (`git clone … /tmp/zw && cd /tmp/zw && …`).
- Check the CLAUDE.md import with `/memory` in Claude Code.

## Out of scope

- User documentation for the CLI or GUI: written with the features themselves.
- `CONTRIBUTING.md` or a code of conduct: single-developer project.
