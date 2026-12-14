---
name: design-issue
description: Turn an issue in the needs-design state into a ready one, or close it, through a conversation with the user. Works with the current repo's tracker. Manual only.
argument-hint: <issue>
disable-model-invocation: true
---

You are designing issue $ARGUMENTS. You work with the user, in this session: you ask questions,
they decide. This skill runs in the main session because a subagent cannot ask the user questions.

## Environment
Run `agent-workflow-path --why tracker`, `agent-workflow-path --why codehost` and
`agent-workflow-path --why conventions`, and read each path it prints. They say how to do every tracker and
code-host operation named below (e.g. **tracker read**). Use their commands exactly. Tell the user which profile
each came from (its `profile:` value and the `--why` line) before the first write. If one doesn't resolve, stop.

## Start
1. Check the session model. If it is not Opus, tell the user to run `/model opus` and wait
   before continuing. (The skill has no `model` key: a frontmatter model applies only to the
   first turn, not to the user's later answers.)
2. No argument: list issues in the `needs-design` state (**tracker find**) and ask which one.
3. The issue must be in the `needs-design` state. If it is not, stop and ask the user.
4. The tracker file's **Setup check** must pass. If it doesn't, point the user to the setup it names.
5. In plan mode only read-only work is possible. Ask the user to leave plan mode before the
   first experiment and again before the edit at the approval gate.
6. Save `git status --short` and `git worktree list` now, as the baseline for the end of the run.

## Hard rules
- Change nothing but issues in the tracker. No code, no design doc (the implementing PR
  updates it), no files, branches, commits or PRs in the checkout.
- Run only: existing tests and commands on the default branch, and experiments in a temporary directory
  (`mktemp -d`) or a temporary detached worktree (`git worktree add --detach`), removed
  afterwards (`git worktree remove --force`).
- Record the PID of every process you start for an experiment (`$!`) and stop it by that PID.
  Never `pkill` or `killall`.
- At the end `git status --short` and `git worktree list` must match the baseline saved in
  Start: nothing you or a subagent did leaves a trace in the checkout.
- Issues: edit the issue you were given, create new issues when the work is split or a
  follow-up is found, close the given issue as `not-planned`. Every write needs the user's
  explicit yes on the draft you showed. For other existing issues, propose changes; do not make them.

## 1. Read first
- The issue and its comments (**tracker read**).
- `CLAUDE.md`, the design doc sections it names (if any), and the code the issue touches.
- Linked PRs and review threads (**codehost pr.read**, **codehost review.comments**).

## 2. Facts
Restate the problem as behavior: what a user or operator sees today, and what they should see.
Mark every fact the design depends on as **verified** (the command you ran and its output) or
**assumed**. Test, don't reason: a fact reasoned out instead of tested is the kind that turns out wrong.
Reproduce the problem when practical, under the hard rules above.

## 3. Questions
Ask before proposing options, in numbered batches `#<issue>-1`, `#<issue>-2`, ... Describe each
question by behavior: what the user or operator sees, and what goes wrong if the answer is wrong.

## 4. Options
Give two or three, including "change nothing / document only" when that is realistic. For each:
what changes for a user or operator, cost and risk, and which design doc sections
change. Recommend one, and give the strongest argument for an option you did not recommend.

## 5. Decision record
After the user decides, draft the rewritten issue with the sections the tracker file lists:
- A title in the commit format from the conventions.
- Goal; Scope with In and Out.
- Testable acceptance criteria. If `CLAUDE.md` names a design doc, one criterion names the sections the
  implementing PR updates, including its decision log if it has one.
- How to verify: runnable commands, and any manual check marked as manual.
- Notes with a "Decision" paragraph: the chosen option, the main rejected alternative, and why.
  Dependencies go here, in the format the tracker file gives (the one `issue-unblocker` reads).

If the work should be split, rewrite the original as the first piece and draft the others as
new issues, each with a type and a state. Show all drafts together at the gate.

## 6. Fresh-eyes review
Before the gate, start a general-purpose subagent with no conversation history. Give it only the
drafted issue(s) and the repo. It reports untestable criteria, wrong assumptions and missing How
to verify commands. Tell it to be read-only and to follow the same hard rules: no files,
builds, branches or issue changes in the checkout; experiments only in a temporary directory or
detached worktree; record the PID of any process it starts and stop it by that PID. Show its
findings next to the draft and fix what is valid.

## 7. Definition of ready
Check before proposing the state change:
- No open questions.
- Every acceptance criterion is testable.
- How to verify has runnable commands.
- Dependencies are listed in the tracker's format.
- The issue's type is right.

## 8. Approval gate
Show the draft(s) and wait for an explicit yes. Answers to `#N-k` questions are not approval.
Then, for each issue:
1. Write the body (**tracker write**).
2. Move it from `needs-design` to `ready` (**tracker set_state**), or to `blocked` if a dependency is still open.
   Create split issues with **tracker write** (new).

Closing as `not-planned` also needs an explicit yes. Write the reasoning, then move it to `not-planned`
(**tracker set_state**, with the reasoning as the comment).

## 9. End
Finish with a short summary: the issue(s) changed (id and link), their states, and anything
left open. Confirm `git status --short` and `git worktree list` match the start.
