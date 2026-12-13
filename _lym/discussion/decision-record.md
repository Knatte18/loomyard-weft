## Goal

```markdown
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
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-13): Build the list and the landing refusal now; the read_only entries follow tenter

Decision: Option (a) without the check-start guard. This run makes the one Go list of autorun paths and the Finalize refusal of a diff adding or changing a listed path, with an operator approval verb that refuses inside a tent. It adds no check-start guard that refuses a tented start. The grants.yaml read_only entries wait for tenter's lym-agent test data to change; file them as a board note naming that wait.

Rationale: Under the shipped policy a refusing start guard would stop every tented start until the grants change lands. The landing refusal already keeps a planted autorun file off main, and the run cannot change the tenter hub, whose orch the parent asks for the test data change.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - approval-paths-never-checked (class design, severity MEDIUM, open in rounds 1)
  - untented-agent-session-can-approve (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
