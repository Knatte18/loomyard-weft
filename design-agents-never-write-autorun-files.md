# Agents never write files that editors or direnv run on open

`agents-never-write-autorun-files` · Task · enhancement, shuttle, batten, ide · draft

Depends on: [`git-under-tent-freeze`](design-git-under-tent-freeze.md)

## Seen

A run's agent can write files that tools outside tenter act on when the operator opens or works in the worktree,
or in the repository after the change lands:

- `.vscode/tasks.json` with `runOn: folderOpen`, and `.vscode/settings.json` keys naming executables,
  such as the interpreter, terminal profiles and tool paths;
- `.envrc`, which direnv runs on `cd`;
- `.idea/` run configurations and similar editor config.

The operator trusts every folder they open themselves, so VS Code's workspace trust is no barrier,
and review is no barrier either: a reviewer is an LLM and may be as compromised as the writer (operator, 2026-12-13).

## Idea

The agents never place such files (operator, 2026-12-13):

- every tented session's policy holds these paths read-only in its worktree;
- a landing refuses a diff that adds or changes one, naming the paths, unless the operator approves it from a host shell.

This closes auto-run on open, not code that an editor extension runs by design, such as `eslint.config.js` under ESLint;
that stays outside this entry.
The list of paths lives in one place in lym, so a newly found trigger file is one line.
