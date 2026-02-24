# Fix the Broken Repository - Writeup

This repository was provided as a Git debugging exercise. The goal was to inspect history, clean up a messy commit, fix mistakes safely, resolve a branch conflict, remove a leaked secret from the working tree, sync branches, and (bonus) recover a lost commit.

## Contents

- `notes.txt` — project notes
- `todo.txt` — task list
- `config.txt` — simple config file
- `secrets.txt` — configuration example (API key removed from current state)
- `auth-notes.txt` — authentication notes from feature branch
- `changelog.txt` — simple changelog
- `TASK1_FINDINGS.md` — Task 1 findings (problematic commits)

## Commands used (high-level)

- Inspect history and changes: `git log --oneline --all --graph`, `git show <sha>`, `git log -p -- <file>`
- Split a commit: `git rebase -i` (edit -> reset -> recommit)
- Fix incorrect content safely: edit + `git commit` (new commit instead of `reset`)
- Resolve conflicts / integrate branch: `git merge --no-ff` (or rebase when syncing)
- Remove leaked secret from current working tree: edit + `git commit`
- Sync branch: `git rebase <base>`
- Recover lost work: `git reflog`, then `git cherry-pick <sha>` (or recover to a temporary branch first)

## What I changed (task-by-task)

### Task 1 — Inspect history

Identified three problematic commits:

1. A mixed-change commit (`quick fix`)
2. A commit that introduced incorrect content into `todo.txt`
3. A commit that added a hardcoded API key in `secrets.txt`

Details are documented in `TASK1_FINDINGS.md`.

### Task 2 — Clean up commit history (split "quick fix")

The `quick fix` commit mixed changes to `README.md`, `notes.txt`, and `config.txt`. I split it into three logical commits with conventional messages while preserving authorship:

- `feat: add project config` (adds `config.txt`)
- `docs: update notes` (notes-only change)
- `docs: update README` (README-only change)

To keep the final history clean, I also ensured the old `quick fix` commit did not get reintroduced when integrating `feature/login` (the original is kept on `backup/with-quick-fix` for reference).

### Task 3 — Fix the mistake safely (no public history rewrite)

The `todo.txt` regression was fixed with a new follow-up commit (`fix: remove stray todo line`) rather than rewriting history.

Why: in a shared/public branch, `git reset`/rebasing after publishing rewrites history and can disrupt other collaborators. A new fix commit is explicit and safe.

### Task 4 — Resolve a merge conflict

While syncing/integrating `feature/login`, a conflict occurred in `notes.txt`.

Resolution approach: keep both sets of valid bullet points (performance/db + authentication/OAuth) and remove conflict markers. The final combined content is preserved.

### Task 5 — Remove leaked secrets (working tree + production approach)

`secrets.txt` initially contained a hardcoded API key. For the exercise, I removed the secret from the current working tree and committed the change.

When publishing the result to a public GitHub repository, GitHub push protection blocked the push because the secret existed in *history*. Since this was a brand-new repository (no collaborators depending on the hashes yet), I rewrote the history to remove the secret from the original commit as well.

If this happened in production, I would also:

- Revoke/rotate the compromised key immediately
- Audit usage and logs for potential abuse
- Remove the secret from git history (e.g., `git filter-repo`) and force-push only if appropriate/approved
- Add secret scanning (pre-commit + CI) to prevent recurrence
- Move secrets to environment variables / a secrets manager

### Task 6 — Rebase and sync

I chose **rebase** for syncing the feature work onto the latest `main` because it keeps the feature commits linear on top of the updated base and avoids unnecessary merge noise.

After that, I merged the cleaned feature work into `main` with a merge commit so the integration step is explicit.

### Task 7 (bonus) — Recover a lost commit via reflog

I used `git reflog show feature/login` to locate a commit that had been dropped by a reset (`104d95f`). I then recovered the work by cherry-picking it back onto `feature/login` (and therefore into `main` when synced).

Result: `helpers.txt` is restored in the branch history via a new commit (`feat: Add helper documentation`).

## Challenges encountered

- `feature/login` integration required a real conflict resolution in `notes.txt` (both sides had valid bullets).
- After rewriting `main` to split `quick fix`, the original `quick fix` commit could be reintroduced if the old feature branch was merged; I rebuilt the merge using a cleaned branch to keep `main` history readable.

## How to avoid these issues on a team

- Keep commits small and single-purpose; avoid “dump” commits like `quick fix`
- Require PR reviews and a clean commit message convention
- Use branch protections to prevent rewriting published history
- Use a secrets manager + `.env` + `.gitignore` (and never commit real keys)
- Enable automated secret scanning in CI

## Recent Updates

- Performance improvements planned
- Database optimization completed
