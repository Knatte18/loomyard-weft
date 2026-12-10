## Goal

```markdown
## Why

The study `docs/research/llm-code-run-unconfined.md` (path 15):
lym starts VS Code on a task worktree, outside every tent.
Once the folder is trusted, VS Code runs `.vscode/tasks.json` tasks marked `runOn: folderOpen`
and applies workspace settings, files an agent can rewrite.

## What to build

Open task worktrees in VS Code's restricted mode, never marking them trusted (`ideengine`, `vscode`).
The prime and Bolt keep today's behaviour.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-10): Keep task windows untrusted, with no separate VS Code instance

Decision: Option C: keep the operator's own VS Code instance and change no user-data-dir. Pin with a test that lym launches task worktrees with no trust-granting flag (no --disable-workspace-trust) and writes no trust state, and document in the ide docs that a task window opens in restricted mode until the operator trusts it, which the operator should decline for task worktrees.

Rationale: VS Code offers no way to force restricted mode from the CLI or from workspace settings, and task windows already open restricted. A separate instance would change the operator's editor setup, which goes past the entry, so the narrower reading applies.

### Added after Discussion (parent, 2026-12-10): No bug fixed: the test pins existing untrusted launches

Decision: Under Option C the run adds a test that pins today's behaviour, no trust-granting flag and no trust state written, plus docs; it fixes no bug, so red-first does not apply.

Rationale: lym already launches task windows untrusted; the run guards that against regression and documents it.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
