---
profile: personal-github
adapter: codehost
system: GitHub pull requests (gh CLI)
---

# Code host: GitHub

Use exactly these commands. If an operation you need is not here, stop and report it; don't improvise one.
`{owner}/{repo}` is written literally: `gh api` fills it in from the current repo.

## Repo
- **default_branch:** `gh repo view --json defaultBranchRef --jq .defaultBranchRef.name`
- **Merging:** only the user merges. Never run `gh pr merge`.
- **after_merge:** `git tidy-merge` (it switches to the default branch, pulls, and deletes merged local branches).

## Pull requests
- **pr.create:** `gh pr create --title '<title>' --body-file <file>`, with the body in a `mktemp` file outside the
  checkout.
- **pr.create_draft:** `gh pr create --draft --base <issue branch> --head <throwaway branch> --title '<title>' --body-file <file>`.
  Only to prove CI fails on a deliberately bad change, when an acceptance criterion asks for it.
  The base is the issue's branch, never the default branch.
  Push the throwaway commit without a local branch: `git push origin HEAD:refs/heads/<throwaway branch>` from a detached HEAD.
- **pr.close:** `gh pr close P --comment '<why>'`, then `git push origin --delete <throwaway branch>`.
  Only for a PR made with pr.create_draft, in the same run, after its failing check run is linked in the real PR.
  Never pass `--delete-branch`: it fails in a worktree.
- **pr.edit_body:** `gh pr edit P --body-file <file>`, with the body in a `mktemp` file outside the checkout.
- **pr.read:** `gh pr view P --json number,title,body,headRefOid,commits`. The linked issue is the `Closes #N` line.
- **pr.diff:** `gh pr diff P`
- **pr.fetch_head:** `git fetch origin pull/P/head`. The head sha is `headRefOid` from `pr.read`.
- **pr.checks:** `gh pr checks P --watch`. On a failure, `gh run view <run-id> --log-failed`.

## Reviews
- **review.post:** one batched review with event `COMMENT`:
  `gh api repos/{owner}/{repo}/pulls/P/reviews --input <json-file>`. The JSON holds `commit_id` (the head sha),
  `event: "COMMENT"` and `comments: [{path, line, side: "RIGHT", body}]`.
- **review.last_commit:** `gh api repos/{owner}/{repo}/pulls/P/reviews --jq '.[-1].commit_id'`
- **review.comments:** `gh api repos/{owner}/{repo}/pulls/P/comments` (each has `id`, `path`, `line`, `body`).
- **review.reply:** `gh api repos/{owner}/{repo}/pulls/P/comments/<comment-id>/replies -f body='<text>'`
- **review.threads:**
  `gh api graphql -f query='query($o:String!,$r:String!,$p:Int!){repository(owner:$o,name:$r){pullRequest(number:$p){reviewThreads(first:100){nodes{id isResolved comments(first:20){nodes{databaseId body}}}}}}}' -f o=<owner> -f r=<repo> -F p=P`
  (`<owner>`/`<repo>` come from `gh repo view --json owner,name`.)
- **review.resolve:**
  `gh api graphql -f query='mutation($id:ID!){resolveReviewThread(input:{threadId:$id}){thread{isResolved}}}' -f id=<thread-id>`

## Setup check
`gh auth status` succeeds, and `git remote get-url origin` is a GitHub URL.
