# 06: Branch rules on main

**Epic:** [0001 Project setup](README.md)
**Owner:** Human
**Status:** Todo
**Depends on:** 01
**Size:** S — one ruleset with a single rule, created with one `gh api` call or in the UI, plus a check. Low risk, easy to undo.

## User story

As the project owner, I want `main` to accept only commits with a verified signature, so that every commit on `main` provably comes from me or from GitHub merging a pull request.

## Description

Repository rules are a setting in your GitHub account, so you set them yourself. The repo is public, so rulesets are available on GitHub Free. Signing itself was set up in story 01, so the first commit on `main` is already verified. This story doesn't need CI, so you can do it any time after story 01. It must be done before the final checkpoint (story 07).

**Decided (2026-11-23):** signed commits are the **only** rule GitHub enforces on `main`.

- No required pull request, no required status checks, no linear-history rule, no force-push or deletion block.
- Those are conventions in `AGENTS.md` (story 05): change `main` only through a PR, merge only when CI is green, squash-merge.
- Squash merges made in the GitHub UI or with `gh pr merge --squash` are signed by GitHub, so they pass the rule. Commits on feature branches don't need to be signed for the merge to pass, because the squash creates a new commit.

### Runbook

#### Prerequisites

- [ ] Story 01 done: `<OWNER>/zwinger` exists, and its verify step showed the initial commit as `verified: true`.
- [ ] `gh` logged in with the `repo` scope.

#### Steps

1. **Create the ruleset** (CLI). The UI path is below, if you prefer it.

   ```sh
   gh api --method POST repos/<OWNER>/zwinger/rulesets --input - <<'EOF'
   {
     "name": "protect-main",
     "target": "branch",
     "enforcement": "active",
     "conditions": { "ref_name": { "include": ["~DEFAULT_BRANCH"], "exclude": [] } },
     "rules": [ { "type": "required_signatures" } ]
   }
   EOF
   ```

   - `<OWNER>`: your GitHub user name.
     **Expected:** JSON with `"id": <RULESET_ID>`, `"name": "protect-main"`, `"enforcement": "active"`. Note the id for rollback.

   **UI alternative:** Repository → `Settings → Rules → Rulesets → New ruleset → New branch ruleset`.
   - Name `protect-main`, Enforcement status **Active**.
   - Target branches: **Add target → Include default branch**.
   - Untick everything that is ticked by default (**Restrict deletions**, **Block force pushes**), then tick only **Require signed commits**.
   - **Create**.
     Docs: <https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets#require-signed-commits>.

#### Verify

```sh
gh api repos/<OWNER>/zwinger/rules/branches/main --jq '.[].type'
cd <REPO_DIR>
git switch main && git pull
git commit --allow-empty --no-gpg-sign -m "test: unsigned push should be rejected"
git push origin main
git reset --hard origin/main
```

- `<REPO_DIR>`: your local `zwinger` repository.

**Expected:**

- The first command prints only `required_signatures`.
- The push is **rejected** with `GH013: Repository rule violations found for refs/heads/main` and "Commits must have verified signatures".
- The `reset` removes the local test commit.
- Don't test with a _signed_ direct push. It would be accepted and land on `main`.

#### Rollback

- Turn it off without deleting it: `Settings → Rules → Rulesets → protect-main → Enforcement status: Disabled`.
- Or delete it: `gh api --method DELETE repos/<OWNER>/zwinger/rulesets/<RULESET_ID>`.

#### Hand back to Claude

- Confirmation that the ruleset is active and the unsigned push was rejected.
- No secrets.

#### Troubleshooting

- **`HTTP 403: Upgrade to GitHub Pro or make this repository public`** → the repo was created private by mistake. Make it public as decided: `gh repo edit --visibility public --accept-visibility-change-consequences`.
- **The unsigned push is accepted** → the ruleset isn't active, doesn't target the default branch, or lacks `required_signatures`. Check `Settings → Rules → Rulesets → protect-main`. Remove the test commit with a PR (`git revert`).
- **A PR merge is rejected with "Commits must have verified signatures"** → it wasn't merged by GitHub, for example a local merge pushed to `main`. Use the GitHub UI or `gh pr merge --squash`.
- **Signing problems on your Mac** (unverified commits, passphrase prompts) → see story 01's troubleshooting.

## Acceptance criteria

- [ ] Given the ruleset, when pushing an unsigned commit directly to `main`, then GitHub rejects it with a rule violation.
- [ ] Given `gh api repos/<OWNER>/zwinger/rules/branches/main`, then it lists only `required_signatures`.
- [ ] Given a PR squash-merged on GitHub, then the new commit on `main` shows as Verified (tested in story 07, T11).

## Technical notes

- `AGENTS.md` (story 05) describes this rule and the conventions around it, so keep the two in sync.
- Squash-only merging was set in story 01. It keeps PR history linear even without a linear-history rule.
- REST docs: <https://docs.github.com/en/rest/repos/rules>.

## Out of scope

- SSH signing setup: story 01.
- Required pull requests, required status checks, linear history, force-push and deletion protection: decided against (see the epic's risks).
- Required reviews, CODEOWNERS.
- Commit signing inside the sandboxes: a sandbox-profile concern (FR-29), not a rule for this repo.
