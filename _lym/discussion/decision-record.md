## Goal

```markdown
Imported from [issue #388](https://github.com/Knatte18/loomyard/issues/388).

A reed code-review fixer re-recorded the tmux sessions with the record command named in `internal/testkit/tmuxrec/recordings_realtmux_test.go`.
That command carries no `--host local`.
Run as written, every scenario failed to save with `no such file or directory` for a directory that exists on the local machine.
The run's temp paths suggest it went to the farm, where the worktree path is absent.
With `--host local` added, the same command wrote all the recordings.

This is abnormal: nothing in the failure says the run left the machine, so the agent had to infer the cause.
Fix both: make the documented record command carry `--host local` (or default to local when the worktree path is not on the farm), and make the save failure name the host the run executed on.

Provenance: task `reed-button-and-broad-tests`, note `burler-code-r1.md`.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - save-test-pins-os-wording (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
