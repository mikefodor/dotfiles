# Dotfiles repo

## Neovim Setup

For Neovim, I'm currently using Lazyvim.  I'm enjoying the plugin ecosystem.

## Claude Code agent workflow

`claude/.claude/` holds a Claude Code workflow for working through issues with agents, with a person deciding at
each checkpoint. It is the general version of the workflow built in
[LoadBalancer](https://github.com/mikefodor/LoadBalancer).

| Piece | Where | What it does |
|---|---|---|
| Skills | `claude/.claude/skills/` | `/design-project` takes a brief to a reviewed design doc and a set of ready issues. `/design-issue` turns a rough issue into one that's ready to build. `/orchestrate` runs plan → build → review → fix → verify, and stops before merge |
| Agents | `claude/.claude/agents/` | `planner`, `implementer`, `reviewer`, `issue-unblocker` |
| Default profile | `claude/.claude/agent-workflow/` | How to talk to the tracker (GitHub Issues), the code host (GitHub), and the commit and branch conventions |
| Scripts | `bash/.local/bin/` | `agent-workflow-path` picks the profile file that applies; `gh-workflow-init` sets up a GitHub repo (labels, issue template, optional commit hook, optional design brief issue, `--no-ci` for local checks only) |

The agents and skills never hard-code a tracker, code host or naming rule. They ask `agent-workflow-path` for the
right profile file and follow its commands, so the same workflow can run against a different setup (e.g. Jira, or
GitLab) by adding a profile instead of editing the agents.

Each profile file is looked up on its own. The first match wins:

1. The repo's own `.claude/agent-workflow/<file>.md`
2. A file for the repo's host (`<file>.d/<host>.md`): overlay first, then default
3. A general `<file>.md`: overlay first, then default

The **default** profile is always installed from this repo. An **overlay** (`~/.claude/agent-workflow.local/`) is
installed only by another set of dotfiles, such as an employer's, and takes precedence while it is present. Each
project's `CLAUDE.md` supplies its own commands, definition of done, design doc and test conventions.
