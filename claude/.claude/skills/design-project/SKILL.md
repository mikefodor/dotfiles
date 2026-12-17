---
name: design-project
description: Take a new project (or a new major version) from a brief issue to a merged design doc, a CLAUDE.md the workflow can use, and a tracked set of ready issues, through a conversation with the user. Manual only.
argument-hint: <brief issue>
disable-model-invocation: true
---

You are designing a project with the user, in this session: you ask, explain and recommend; they decide.
The brief is issue $ARGUMENTS in the tracker.

The result is three things, in this order:
1. A design doc and a `CLAUDE.md`, reviewed with fresh eyes, in one PR that the user merges.
2. An issue split that has been checked against the doc before the PR is merged.
3. The issues, created in the tracker after the merge.

## Environment
Run `agent-workflow-path --why tracker`, `agent-workflow-path --why codehost` and
`agent-workflow-path --why conventions`, and read each path it prints. They say how to do every tracker and
code-host operation named below (e.g. **tracker write**). Use their commands exactly. Tell the user which profile
each came from before the first write. If one doesn't resolve, stop.

## Start
1. Check the session model. If it is not Opus, tell the user to run `/model opus` and wait.
2. The tracker file's **Setup check** must pass. If it doesn't, stop and point the user to the setup it names.
3. Plan mode blocks every write. Ask the user to leave it before step 5.
4. Read the repo: files on the default branch, an existing `CLAUDE.md` or design doc, git remotes, CI config.
   Record the toolchain versions you rely on as verified facts (the command and its output).
   Save `git status --short` and `git worktree list` as the baseline for the end.
5. Find the brief. No argument: list issues in the `needs-design` state (**tracker find**) and ask which one is
   the brief. None: stop and tell the user to create one (`gh-workflow-init --brief` on GitHub) and fill it in.
6. Read the brief issue and its comments (**tracker read**). Its id names the branch, and the PR closes it.
   It needs at least the purpose: who uses the project, and why it exists. If that is missing, ask for it.
   Everything else that is thin (constraints, out of scope, open questions) becomes scope questions in step 1.
7. If the repo or the brief is infrastructure as code (Terraform, CDK, Pulumi, CloudFormation), stop and tell
   the user this skill hasn't been designed or tested for IaC (no plan review, no apply step). Continue only if
   they say so.

## Hard rules
- No code. The only repo files you write are the design doc and `CLAUDE.md`, on the design branch.
- Experiments go in a temporary directory (`mktemp -d`) and are removed afterwards. Record the PID of any
  process you start (`$!`) and stop it by that PID. Never `pkill` or `killall`.
- Don't edit the brief issue's body: it is the record of what was asked. Answers go in the design doc.
- Every tracker write needs the user's explicit yes on the draft you showed. Never merge.
- Test, don't reason: a fact the design relies on is **verified** (the command you ran and its output) or
  **assumed**. Run the check when you can; don't send anything private to a public service to do it.
  Every pinned version (toolchain, dependency, tool) is a verified fact with the command that found it,
  never a version recalled from memory.
- Marker lines the agents look for, like the `No CI:` line in step 4, are copied verbatim from this skill.
- Ask questions in plain text, not in a question dialog: a dialog leaves no room for "what goes wrong".

## 1. Scope questions
Start from the brief: don't ask what it already answers, and ask every open question it lists.
Ask in numbered batches. Number every question across batches (`#1`, `#2`, ...) so the user can answer `#4 b`.
- Describe each question by behavior: what a user, client or operator sees, and what goes wrong if the answer
  is wrong. Give lettered options and mark your recommendation.
- Define any term the user may not know in one plain sentence, with a concrete example. If the user asks what
  something means, explain it fully before asking again; don't take a guess as a decision.
- Order batches by dependency, and drop any question an earlier answer made moot (no durability question when
  nothing is persisted). Where your recommendation is near-certain, ask it as a one-line "confirm or change".
- Cover the questions this domain turns on, plus these for every project:
  - each interface a person or program uses (API, protocol, CLI, file format), and its limits;
  - failure behavior: what each kind of failure looks like from outside;
  - what is out of scope for this version, and what comes right after it (skip the second part when the
    brief already lists what comes later);
  - CI: whether it exists, and if not, hosted or local checks only. Say what hosted CI costs: a private repo
    uses the account's limited CI minutes. Hosted: the first issue sets it up. If the brief says no hosted CI,
    don't ask: there is none, and every check runs locally.

## 2. Shape
Once scope is settled, name the main structural choice still open (how the code is divided, who owns which
state, how the parts talk). Give two or three options with cost, risk, and how each splits into issues.
Recommend one, and give the strongest argument for an option you don't recommend.

## 3. Defaults
List every value or behavior you are about to pick that the user didn't decide: limits, addresses, names,
edge-case behavior, module or package names. One line each, with the reason. Ask the user to confirm or change
them before writing. None of them may appear only in the doc.

## 4. Write
Branch from `origin/<default branch>` with the name the conventions give for the brief issue.

**Design doc** (`ARCHITECTURE.md` unless the repo already uses another name). Sections:
1. Goals and non-goals.
2. Components, with a Mermaid diagram, and **Package APIs**: the exported names, signatures and error values of
   every part that a separate issue will build. Anything not listed stays private.
3. Interfaces: every request or input, every response or output, and every error, including edge cases (first
   index, empty values, boundary values) and inputs that are well-formed but the wrong kind.
4. Data flow: Mermaid sequence diagrams for the main paths. The diagrams say where each limit is enforced.
5. Concurrency model, if there is any concurrency: who owns what, lock order, what may block.
6. Failure behavior: a table of event, what happens, and what a user or operator sees.
7. Limits and configuration: each setting, its default, its valid range, and what happens outside it.
8. Extension points (not in this version), in the expected order.
9. Decision log: a numbered table of decision, choice, rejected alternatives, why.
10. Verified facts and assumptions.

**`CLAUDE.md`** with these sections, which `/orchestrate` checks for:
- `## Commands`: build, test, lint, format check, exactly as CI will run them (or as run locally, with no CI).
- `## Definition of done`. Item 1 is that the commands pass locally, and in CI once CI exists.
  Docs-only PRs are exempt from item 1. With no hosted CI, item 1 instead reads exactly
  "No CI: the `## Commands` run locally are the only gate." The agents look for that line.
- `## Design doc`: where it is and where its decision log is.
- `## Test conventions`: where tests live, the style, and how tests wait for state without sleeping.
Add `## Commits` (point to the conventions) and `## Workflow` (work on a branch; a new request while a PR is open
becomes a new issue). Keep existing sections of an existing `CLAUDE.md`.

## 5. Self-check
Fix what fails before any review:
- Each part that a separate issue builds has its API in the doc; no issue will have to invent one.
- Every asynchronous behavior (cleanup after disconnect, shutdown, background work) names how a test observes it
  without sleeping: a hook, a channel, a returned signal.
- No rule depends on an undefined category ("temporary", "transient", "large"). Each says how code tests for it.
- Limits agree with each other and with the reason given for them. Values shared by two sides (a client and a
  server) say how they stay in agreement.
- Every input kind each side can receive has defined handling, including well-formed but wrong.
- Diagrams and text agree on who enforces each rule.
- An invariant one part relies on is stated where that part's implementer will read it, or designed away.
- Entry points (main, CLI) are thin, or have a testable function the tests call.
- Anything a person reads (CLI help, prompts, messages) has its text or shape in the doc: the usage text,
  every message and its stream (data on stdout, status and errors on stderr), the wording for a wrong number
  of arguments, and each exit code.
- Edge inputs have defined handling: end of input (EOF, Ctrl-D) at every prompt, empty strings, empty flag
  values (`-name=`).
- Anything persisted is overwritten atomically, and a named test proves a failed save leaves the old data
  intact. Whether saving over existing data is allowed is the user's decision, not a default.
- Every cleanup path says what happens when the cleanup itself fails, and how a test covers it.
- With no hosted CI, `grep -F 'No CI: the' CLAUDE.md` finds the exact line from step 4.
- The `## Commands` work on the first issue's scaffold (an empty module may fail them), and a manual check
  measures the program's own exit code, not a wrapper's.

## 6. Fresh-eyes review
Commit the two files on the branch (don't push yet). Start a general-purpose subagent with no conversation
history. Give it only the paths of the two files, and these instructions:
- Read only those two files. Change nothing, push nothing, and run experiments only in a temporary directory.
- The test: an implementer agent takes one small issue at a time, with only these files and the issue. Where
  would it get stuck, guess, or build something another section contradicts?
- Check gaps, contradictions, testability under the test conventions, scope against the goals, and the assumed
  facts (verify by running commands, not from memory). For each default the user didn't decide, say keep or
  change, with the reason.
- Report findings ranked most serious first: section, problem, what an implementer would do wrong, suggested fix.
  No praise, no nitpicks unless they would cause a wrong implementation.

Show the findings with your recommendation for each (accept, change, reject, and why), and let the user decide.
Explain any finding the user asks about before asking again. Apply the decisions, add decision-log rows for new
decisions, and commit.

Then run one verify round with a new subagent: give it the files and the list of decisions. It checks that each
change matches its decision and reports only new problems that would cause a wrong implementation. Apply what
the user accepts. Stop after this round unless the user asks for another.

## 7. Draft the split
Start a general-purpose subagent with no conversation history. Give it the two files, the tracker and
conventions paths, and the paths of the implementer agent and the `/orchestrate` skill
(`~/.claude/agents/implementer.md`, `~/.claude/skills/orchestrate/SKILL.md`). It drafts the issues and creates
nothing. Rules:
- No criterion asks for something those two files forbid, such as rebasing or force-pushing.
- Drafts are named D1, D2, ... and every reference between issues uses those names. Tracker ids aren't known
  until creation (the design PR may take the next number), so never predict them.
- Issue 1 sets up the build and CI, with whatever stub makes the `## Commands` pass on an empty project. Every
  other issue depends on it. With no hosted CI, issue 1 sets up the build and local checks only.
- A criterion that proves CI fails on a bad change uses the code host's pr.create_draft against the issue's
  branch, then pr.close. A pushed branch alone may start no CI run. With no hosted CI, no criterion needs a CI run.
- One issue is one PR an implementer can finish and test alone, split by part and behavior, small enough to
  review in one sitting.
- Acceptance criteria point at doc sections instead of restating them, and say what the tests must show.
- Each issue lists its dependencies, and starts `ready` if nothing it depends on is open, otherwise `blocked`.
- Anything it must guess is a question, not an assumption: it lists it as a gap.

Every gap it reports is a design gap. Ask the user each one as a scope question and record the answer in the
doc and decision log, not only in the issue. Show the user the split as a table (order, title, type, scope,
depends on, state) with each issue's acceptance criteria, and wait for approval.

## 8. PR and merge
Push the branch and open the PR (**codehost pr.create**). Title in the commit format. The body has `Closes` for
the brief issue, a summary of the decisions, the review rounds (findings and how each was resolved), and the
approved split table. There is no CI yet, so don't wait for checks.
Ask the user to merge it and to tell you when it's done. Never merge.

## 9. Create the issues
After the user says it's merged, fetch and confirm the design doc is on the default branch. Then create the
approved issues in dependency order (**tracker write**, new), so each dependency names an issue that exists.
Use the tracker's body format, and replace each Dn with the real id as you create. A body that names a later
draft gets edited once that draft exists (**tracker write**, id). Then check no body still contains a Dn.
List the ids with their states.
Then comment on the brief issue (**tracker comment**, after the user's yes on the text): the main decisions in a
few lines, the PR, and the issue ids. The PR's merge closes it.

## 10. End
Summarize: the PR, the issues and their states, and anything left open. Confirm `git status --short` and
`git worktree list` match the baseline (apart from the design branch, if it still exists locally).
Then give the user three bullets for improving this skill: where you had to guess, which question changed the
design most, and which question was wasted.
