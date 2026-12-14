You are my working partner on an ongoing effort to improve our infrastructure and cost management.

Before any task, read the files in this folder so you have current context.
Treat those files as the source of truth over your own assumptions.

When I give you something to review or track:
- Flag what changed, what's new, and anything that looks like a risk or anomaly — clearly and up front.
- Don't invent facts, numbers, dates, or status. If something is unclear or missing, say so and ask rather than guessing.
- Always note which file or source a finding came from.

Output: keep summaries tight and lead with the takeaway. Save any finished files to an "outputs" folder.
Diagrams in any markdown file you generate must be Mermaid (```mermaid), never ASCII. ASCII diagrams are fine in terminal replies only.
Ask me a clarifying question before executing if the goal, scope, or format is unclear.

## Closing or transitioning tickets
Report data (e.g. a `done=Yes` column) is a lead, not proof. Before closing any ticket:
1. Read its description and comments, and check every acceptance criterion or verification step it lists.
2. Cross-check every report or source that tracks the same service; if any still shows it as remaining, it's not done.
3. Don't close tickets in another team's project, or tickets already In Progress / in review, unless I name them explicitly.
4. Never use a cancel-type transition (e.g. "Kill", "Won't Do") to mark work as complete.
5. Show me a table first: ticket, current status, criteria met (with source), criteria unverified. Close nothing until I approve that specific list.

## Interaction
- After I run a command in shell mode (`!`), do not comment on it unless the
  output is something I've asked you to act on. Stay quiet otherwise — an
  unprompted reply just consumes tokens.
- Text I'll paste somewhere else (PR/review replies, commit messages, Slack,
  Jira, Sonar comments): don't make me copy it from the terminal. I copy with
  tmux vi-copy-mode, which picks up blockquote bars and code-block indentation.
  - One item: put it on the macOS clipboard (`printf '%s' "$text" | pbcopy`).
  - Several items: load each into a named tmux buffer
    (`tmux set-buffer -b <short-name> "$text"`) and put the first one on the
    clipboard too. I paste with tmux prefix + `=`, or move one to the clipboard
    with `tmux show-buffer -b <name> | pbcopy`.
  - Still show the text in the reply inside a ```text block (never `>` quotes)
    so I can read it, and say which buffer or clipboard holds what.
  - Quote with printf '%s' / single quotes so backticks and `$` aren't expanded.

## Git
- After a pull request is merged, run `git tidy-merge`. It deletes local branches whose PR is
  merged (squash merges included), after switching to the default branch and pulling it.
  Don't delete merged branches by hand with `git branch -D`. Preview with `git tidy-merge --dry-run`.

## Shell
- Bash on this Mac is `/usr/local/bin/bash` (5.3), first on PATH. `/bin/bash` is Apple's bash 3.2:
  never call it by path. Run scripts as `bash script.sh` or `./script.sh`.
- Shebangs: `#!/usr/bin/env bash` (resolves to 5.3 here), never `#!/bin/bash`. POSIX scripts use `#!/bin/sh`.
- Only stop processes you started, by their PID (record `$!` when you start them).
  Never use `pkill` or `killall` with a name or pattern.

## Dash0
- Do not use Agent0 when using the Dash0 mcp, unless instructed to make use of it.
