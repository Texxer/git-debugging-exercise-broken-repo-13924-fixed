# Task 1 Findings (History Inspection)

This repo intentionally contains a few "bad practice" commits. Here's what I found when inspecting history with commands like:

- `git log --oneline --all --graph`
- `git show <sha>`
- `git log -p -- <file>`

## 1) Mixed, unrelated changes ("quick fix")

- Problematic commit: `2ee27fa` (message: `quick fix`)
- Why it’s a problem: it bundles unrelated changes into a single commit:
  - modifies `README.md`
  - modifies `notes.txt`
  - adds `config.txt`

This makes review, rollback, and root-cause analysis harder.

## 2) Incorrect content introduced

- Problematic commit: `1fe0551` (message: `refactor: Update todo list with progress`)
- Why it’s a problem: it introduced a stray/incorrect line into `todo.txt`.

Per the exercise requirements, this was fixed via a new follow-up commit (no public-history rewrite): `c2a3123`.

## 3) Sensitive information committed (API key)

- Problematic commit (as provided in the original exercise history): `0b81f2b` (message: `feat: Add configuration file`)
- Why it’s a problem: it introduced `secrets.txt` containing a hardcoded API key (`API_KEY=sk_live_...`).

Note: when publishing to a public GitHub repository, GitHub push protection blocks pushes that contain secrets in history. So before pushing, I rewrote the secret-introducing commit so `secrets.txt` is created with `API_KEY=` (blank) instead. In the published history, that rewritten commit is `57b3894`.

## Notes

- The original `quick fix` commit is preserved on `backup/with-quick-fix` for reference, but it is not part of the cleaned `main` history.
