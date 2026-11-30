# PR Submission Flow

End-to-end flow for turning local work into an open PR: branch → commit → push → PR.

## When It Applies

Submission mode requires **explicit submit intent** in the request, e.g. '提PR', '提交 PR', '创建 PR', 'open a PR', 'submit a PR'.

- Explicit submit intent is the user's authorization for the branch, commit, push, and PR creation steps below; do not ask an extra "should I proceed" question
- Requests that only want text ('生成 PR 内容', '写 PR 描述', 'draft PR description') stay in draft mode: output the title and description, run no write commands
- If intent is unclear, use draft mode

## Preflight (read-only)

Run before any side effect; stop and report if a check fails.

1. `git status --porcelain` and `git branch --show-current`
2. `gh auth status` — if `gh` is missing or not authenticated, stop, tell the user, and output the draft text instead
3. Resolve the **target repo** and **base branch**:
   - **Default target is the upstream repo**, never the user's own fork, unless the user names another target
   - `upstream` remote exists → target repo is `upstream`, push remote is `origin` (fork workflow), PR head is `<fork-owner>:<branch>`
   - no `upstream` remote, but `origin` is a fork (`gh repo view --json isFork,parent`) → target repo is the parent; add it as a `upstream` remote if missing, push remote is `origin`
   - otherwise → target repo and push remote are both `origin`
   - base branch: user-specified, else the target repo's default branch (`gh repo view <target> --json defaultBranchRef`), else `main`, else `master`
   - several remotes and none is clearly the target → ask the user
4. Read the target repo's contribution rules (see Step 4); `git fetch <target-remote> <base>` so the diff baseline is current
5. Detect existing work to submit:
   - nothing staged, unstaged, untracked, and no local commits ahead of `<target-remote>/<base>` → stop: nothing to submit
6. Existing PR check: `gh pr list --repo <target> --head <branch> --state open` — if an open PR exists for the current feature branch, do not create another; push new commits if any, then report the PR URL

## Step 1 — Branch

- Current branch is the base branch (`main` / `master` / resolved base): create a new branch before committing. Name it with the `branch-name` skill rules (`<prefix>/<slug>`, English, top-ranked candidate), derived from the pending changes (working-tree diff, or `<target-remote>/<base>...HEAD` when only local commits exist). Use `git switch -c <name>`
- If local commits already sit on the base branch ahead of the remote, the new branch carries them; leave the local base branch untouched (never reset or force-move it)
- Current branch is already a feature branch: keep it, do not rename
- Branch name already exists locally or on the remote: append a short disambiguating suffix, never overwrite

## Step 2 — Stage and Commit

Skip when the working tree is clean and all work is already committed.

1. Staging scope:
   - something is already staged → commit only the staged changes, leave the rest untouched, and mention what was left out
   - nothing staged → stage tracked modifications plus untracked, non-ignored files
2. Before staging everything, scan the file list for likely secrets or local artifacts (`.env*`, private keys, credentials, tokens, large binaries). If any appear, stop and ask; never stage them silently
3. Generate the message and commit with the `commit-message` skill rules: Conventional Commits, English by default (or the user's explicit language), normalized by `format_commit_message.py`, committed via `git commit -F`, no `Co-authored-by` or attribution trailers
4. If the `commit-message` skill (and its `format_commit_message.py`) is not installed alongside, write the message by the same rules by hand: header ≤ 72 chars, one blank line before the body, contiguous bullets, no trailers
5. Signing: follow the repository's Git config; let GPG/pinentry prompts surface normally
6. If the commit fails (hooks, signing), report the key reason and stop; do not use `--no-verify`

## Step 3 — Push

- `git push -u origin <branch>` (the fork remote in fork workflow)
- Never force-push, never push directly to the base branch
- If push is rejected, report the reason and stop

## Step 4 — Compose PR Content

Follow the normal `pr-content` steps (diff against `<target-remote>/<base>...HEAD`, type, title, description) with these rules:

- Detect and use the target repo's PR template first (see [pr-template-detection.md](./pr-template-detection.md)); this is the "upstream PR requirements" step. Read it from the target repo, not just the fork: local file first, then `git show <target-remote>/<base>:<path>`, then `gh api repos/<target>/contents/<path>?ref=<base>`, and finally the target owner's `<owner>/.github` repo when the target repo has no template
- Also read the target repo's contribution rules (`CONTRIBUTING.md`, `.github/CONTRIBUTING.md`, `docs/CONTRIBUTING.md`, plus commitlint/PR-title check configs when present) and **follow them over this skill's defaults**: PR title format, branch naming, commit message format, DCO sign-off (`git commit -s`), required issue linking, draft/CLA expectations
- Rules that apply before the PR exists (branch name, commit format, sign-off) must be applied in Steps 1–2, so read these rules during Preflight
- Where the rules are ambiguous or conflict with each other, ask the user instead of guessing
- Submit a **single** language: the user's explicit choice, else the template's language, else English. Do not submit bilingual text as one PR
- Ground every statement in the diff and commits

## Step 5 — Create the PR

```bash
gh pr create --repo <target> --base <base> --head <head> --title "<title>" --body-file <file>
```

- Write the description to a temporary file and pass it via `--body-file`; do not inline multiline bodies
- Same-repo workflow: `--head <branch>`; fork workflow: `--head <fork-owner>:<branch>`
- Create a regular PR unless the user asks for a draft (`--draft`)
- Do not add reviewers, labels, assignees, or milestones unless the user asks

## Result Report

Return a short summary:
- branch name (and whether it was newly created)
- commit hash and header (when a commit was made)
- push result
- PR URL, target repo and base
- which PR template was used, or that none was found
- anything skipped or left out (unstaged files, existing PR, failed step)

On any failure, stop at that step, list the steps already completed, and never claim success for steps Git or `gh` did not confirm. Do not retry with force flags or bypass options.
