---
profile: personal-github
adapter: tracker
system: GitHub Issues (gh CLI)
---

# Tracker: GitHub Issues

Use exactly these commands. If an operation you need is not here, stop and report it; don't improvise one.

## Ids and references
- An issue id is `#N`; in commands, use the bare number `N`.
- A PR closes its issue with a line `Closes #N` in the PR body.

## States
| Workflow state | GitHub |
|---|---|
| `needs-design` | label `needs:design` |
| `ready` | label `status:ready` |
| `blocked` | label `status:blocked` |
| `done` | issue closed with reason `completed` |
| `not-planned` | issue closed with reason `not planned` |

Type labels: `type:bug`, `type:feature`, `type:chore`. A new issue gets one type label and one state label.

## Issue sections
The body uses these `##` headings, in this order: Goal, Scope (with **In:** and **Out:** lists), Acceptance criteria
(a `- [ ]` list), How to verify, Notes.

- Dependencies: a Notes line `Depends on: #A, #B`.
- Blocked on a person: a Notes line starting `Blocked on a decision`.

## Operations

### read(id)
`gh issue view N --json title,body,labels,state,comments`
(Don't use bare `--comments`: off a terminal it drops the body.)
Dependencies: take every `#A` on the `Depends on:` line, then `gh issue view A --json state --jq .state` for each.
`CLOSED` means done.

### find(state)
`gh issue list --state open --label <state label> --json number,title`

### write(id | new, body, type, state)
Write the body to a `mktemp` file outside the checkout, use it, then delete it.
- Rewrite: `gh issue edit N --body-file <file>`
- Create: `gh issue create --title '<title>' --body-file <file> --label <type label> --label <state label>`

### set_state(id, state, comment?)
- Between open states: `gh issue edit N --remove-label <old label> --add-label <new label>`
- `done`: `gh issue close N --reason completed --comment '<comment>'`
- `not-planned`: `gh issue comment N --body-file <file>`, then `gh issue close N --reason "not planned"`

Closing (`done` or `not-planned`) always needs the user's explicit yes first.

### comment(id, file)
`gh issue comment N --body-file <file>`

## Setup check
`gh label list --limit 200 --json name --jq '.[].name'` must include `needs:design`, `status:ready`,
`status:blocked`, `type:bug`, `type:feature` and `type:chore`. If any are missing, stop and tell the user to run
`gh-workflow-init` in the repo.
