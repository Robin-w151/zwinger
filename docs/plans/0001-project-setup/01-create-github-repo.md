# 01: Create GitHub repo and initial commit

**Epic:** [0001 Project setup](README.md)
**Owner:** Human
**Status:** In progress
**Depends on:** –
**Size:** S — a handful of `gh` and `git` commands, including a one-time SSH signing setup. Visibility (public) and licence (MIT) are already decided.

## User story

As the project owner, I want commit signing set up and a GitHub repository with a signed first commit on `main`, so that Claude can work on a feature branch and every commit on `main` is verified from the very first one.

## Description

Creating a repository under your GitHub account, choosing its visibility and registering a signing key are account actions, so you do them yourself. Today the local repo has no commits and no remote. This story sets up SSH commit signing first, then makes `main` exist both locally and on GitHub, with the spec and this plan as its first, signed content. Story 06 later makes signatures mandatory on `main`.

### Runbook

#### Prerequisites

- [x] GitHub account with permission to create repositories.
- [x] `gh` installed (it is: `/opt/homebrew/bin/gh`) and logged in.
- [x] An SSH key pair on your Mac, for example `~/.ssh/id_ed25519.pub`. Create one with `ssh-keygen -t ed25519` if needed.
- [x] The email in `git config user.email` is a verified email on your GitHub account (`gh api user/emails --jq '.[] | select(.verified) | .email'`). Otherwise GitHub shows signed commits as Unverified.
- [x] Aware that the repo is **public**: everything in `docs/` (spec and plans) is visible from the first push. Check it contains nothing you want private.

#### Steps

1. **Check the gh login and scopes**

   ```sh
   gh auth status
   gh auth refresh -s workflow,admin:ssh_signing_key
   ```

   **Expected:** `Logged in to github.com account <YOU>`. After the refresh, the token scopes include `repo`, `workflow` and `admin:ssh_signing_key`. Pushing `.github/workflows/*` in story 04 needs `workflow`. Step 3 needs `admin:ssh_signing_key`.

2. **Turn on SSH commit signing in git** (skip if `git config --global gpg.format` already prints `ssh` and signing works)

   ```sh
   git config --global gpg.format ssh
   git config --global user.signingkey <PUBLIC_KEY_PATH>
   git config --global commit.gpgsign true
   ```

   - `<PUBLIC_KEY_PATH>`: path to your public key, e.g. `~/.ssh/id_ed25519.pub`.
     **Expected:** no output. From now on `git commit` signs every commit, including the ones Claude makes on this Mac.

3. **Add the key to GitHub as a signing key**

   ```sh
   gh ssh-key add <PUBLIC_KEY_PATH> --type signing --title "<KEY_TITLE>"
   ```

   - `<KEY_TITLE>`: any label, e.g. `MacBook signing`.
     **Expected:** `✓ Public key added to your account`. An authentication key isn't enough. GitHub needs the key registered as a **signing** key.

4. **Go to the project and check the state**

   ```sh
   cd <REPO_DIR>
   git status
   ```

   - `<REPO_DIR>`: your local `zwinger` repository.
     **Expected:** `On branch main`, `No commits yet`, untracked `docs/`.

5. **Make the initial commit with the docs**

   ```sh
   git add docs/
   git commit -m "docs: add product spec and plan for epic 0001"
   ```

   **Expected:** one commit, with files `docs/spec.md` and `docs/plans/0001-project-setup/*`. If your key has a passphrase, you may be asked for it.

6. **Create the GitHub repository and push `main`**

   ```sh
   gh repo create zwinger --public --source=. --remote=origin --push \
     --description "Supervises Docker sbx sandboxes running coding agents on macOS"
   ```

   **Expected:** `✓ Created repository <YOU>/zwinger on GitHub`, `✓ Added remote`, `✓ Pushed commits`.

7. **Set repository merge options** (squash only, delete branches after merge, which keeps the history of `main` linear)
   ```sh
   gh repo edit --enable-squash-merge --enable-merge-commit=false \
     --enable-rebase-merge=false --delete-branch-on-merge
   ```
   **Expected:** `✓ Edited repository <YOU>/zwinger`.

#### Verify

```sh
git remote -v
git log --oneline origin/main
gh api repos/<YOU>/zwinger/commits/main --jq '.commit.verification | {verified, reason}'
gh repo view --json name,visibility,defaultBranchRef,squashMergeAllowed,mergeCommitAllowed,rebaseMergeAllowed,deleteBranchOnMerge
```

**Expected:**

- `origin` points to `github.com/<YOU>/zwinger`.
- `origin/main` has the one commit.
- The signature check prints `{"verified": true, "reason": "valid"}`.
- The JSON shows `visibility: "PUBLIC"`, `defaultBranchRef.name: "main"`, `squashMergeAllowed: true`, `mergeCommitAllowed: false`, `rebaseMergeAllowed: false`, `deleteBranchOnMerge: true`.

#### Rollback

- Delete the remote repository: `gh repo delete <YOU>/zwinger --yes`. This needs the `delete_repo` scope: `gh auth refresh -s delete_repo`.
- Remove the remote locally: `git remote remove origin`. The local commit can stay.
- Turn off signing locally: `git config --global --unset commit.gpgsign`. Remove the key on GitHub with `gh ssh-key list` and `gh ssh-key delete <KEY_ID>`.

#### Hand back to Claude

- The repo URL (`https://github.com/<YOU>/zwinger`).
- Confirmation that the signature check printed `verified: true`.
- No secrets. The private key never leaves your Mac.

#### Troubleshooting

- **The signature check shows `"verified": false` with `"reason": "unsigned"`** → step 2 wasn't applied before the commit. Run step 2, then `git commit --amend --no-edit -S` and `git push --force-with-lease origin main`. This is fine now, because the ruleset doesn't exist yet and nobody else uses the repo.
- **`"reason": "unknown_key"`** → the key was added as an authentication key only. Repeat step 3 with `--type signing`.
- **`"reason": "bad_email"` or `"unverified_email"`** → `git config user.email` isn't a verified email on your account. Fix the email, then `git commit --amend --reset-author --no-edit` and `git push --force-with-lease origin main`.
- **`error: Load key "…": invalid format`** → `user.signingkey` points at the private key or at a wrong path. Point it at the `.pub` file.
- **`git commit` asks for a passphrase every time, or fails in Claude's non-interactive sessions** → load the key into the agent with `ssh-add --apple-use-keychain <PRIVATE_KEY_PATH>`.
- **`gh repo create` says the name already exists** → a repository `zwinger` already exists on your account. Either use it (`git remote add origin git@github.com:<YOU>/zwinger.git && git push -u origin main`) or choose another name and tell Claude.
- **Push rejected: `refusing to allow an OAuth App to create or update workflow`** → this happens later, in story 04: run `gh auth refresh -s workflow`.
- **`git commit` fails: `Please tell me who you are`** → set `git config user.name` and `user.email` for this repo or globally.

## Acceptance criteria

- [ ] Given the local repo, when running `git log origin/main`, then it shows the initial commit with `docs/`.
- [ ] Given `gh api repos/<YOU>/zwinger/commits/main`, then `commit.verification.verified` is `true`.
- [ ] Given the GitHub repo, when viewing its settings, then only squash merge is allowed and head branches are deleted on merge.
- [ ] Given `gh repo view --json visibility`, then it reports `PUBLIC`.

## Technical notes

- gh docs: <https://cli.github.com/manual/gh_repo_create>, <https://cli.github.com/manual/gh_repo_edit>, <https://cli.github.com/manual/gh_ssh-key_add>.
- SSH signing: <https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification#ssh-commit-signature-verification>.
- Story 02 branches `feat/project-setup` off this commit.
- The workspace `Cargo.toml` (`repository = …`) and the README (story 05) use the repo URL.

## Out of scope

- Making signatures mandatory on `main` (the ruleset): story 06.
