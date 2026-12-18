## Goal

```markdown
The gate ratchet (task `gate-package-ratchet`) counts the processes a test starts and its waits through `internal/testkit`, and leaves out two things:

- A process a test starts with `exec.Command` outside git and tmux goes uncounted: about 277 lines in test files across more than 20 packages, most in `cmd/lym`, `internal/reedcli` and `internal/proc`.
- A timer wait inside a `select` or a channel receive goes uncounted.

The arbiter of that run accepted the gap for the run (finding F11 of round 1 at Code-Bouncer), leaving CPU time as the measure of both.
The `costkit` package doc states the gap.

## Work

- Add a counted process start to `internal/testkit` and switch those tests to it.
- Add a counted wait helper for polls and move the existing polls onto it.
- Update the package doc that states the gap.
- Newly counted operations raise package counts over their ratchet baselines; raise those baselines through the stated step the ratchet provides.

A process that production code starts stays out of reach of a test kit.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - loop-lock-hold-detached-from-probegrace (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
