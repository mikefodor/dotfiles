---
profile: personal-github
adapter: conventions
---

# Conventions (defaults)

The project's `CLAUDE.md` overrides anything here that it states.

## Commits
- Use Conventional Commits: `type(optional-scope)!: description`.
- Types: feat, fix, docs, style, refactor, perf, test, build, ci, chore, revert.
- Subject in the imperative mood ("add", not "added"), at most 71 characters.
- Enforcement: if the repo has a `commit-msg` hook (`git config core.hooksPath`), it checks this. When it rejects a
  message, fix the message. Never use `--no-verify`.
- Add new commits to a pushed branch. Don't amend, rebase or force-push pushed commits.

## Pull requests
- The title is a Conventional Commit subject: squash merges put it on the default branch.
- If the repo squash-merges and appends ` (#N)`, the title must leave room for it within 71 characters.

## Branches
- One branch per issue: `<commit type>/<issue number>-<short-slug>`, e.g. `feat/12-round-robin`.
- The commit type follows the issue's type label: `type:bug` → `fix`, `type:feature` → `feat`,
  `type:chore` → `chore`, unless the issue's title says otherwise.
- Branch from `origin/<default branch>`.
