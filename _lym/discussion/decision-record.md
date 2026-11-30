## Goal

```markdown
## Seen

The run checklist's last line often reads "waiting on nothing" while the run is busy, so the run looks stuck (operator, 2026-11-30).
Example: `decision-add-no-push-wait` in Finalize showed "waiting on nothing" while `lym loom status` gave
`waiting: "Finalize: verify running 30s (lym gate test --wait --gate finalize)"`.

`checklistWaitLine` in `internal/loomcli/checklist.go` returns `checklistWaitNothing` for a running run whose `waitNote` is empty,
and for every state but running, awaiting, blocked and failed.
The `waitNote` it reads for a running run is not the `waiting` text `lym loom status` prints, though its doc comment says it is.

## Operator decision (2026-11-30)

The line must never say "waiting on nothing" while the run waits on something; it is misleading.

## Idea

- For a running run, show what `lym loom status` shows under `waiting`: the gate and how long it has run, the agent the row waits on, and so on.
- Say "waiting on nothing" only when the run is truly idle; else name the current row and what it does.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - observed-verify-case-cause-untraced (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
