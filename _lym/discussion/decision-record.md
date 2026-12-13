## Goal

```markdown
## Aim

Prove live that KWin's `callDBus` reaches the exported `org.loomyard.KWinPlace.Report` method,
the session-bus back channel kwinplace-no-user-journal landed without a live run.
Its arbiter accepted that gap (finding F3 of round 1 at Code-Bouncer),
relying on the journal fallback the decision record keeps.

## Who runs what

The writer cannot reach the session bus or a live KWin session from its pane, so the operator runs the trials from a host shell:

1. On a Plasma 6 Wayland desktop, from the lym repository checkout on `main` after the landing:
   `lym gate test --tier 3 ./internal/kwinplace -- -run TestContract_TheRealKWinAnswersAsRecorded`
2. On the domain-user machine whose UID sends KWin's script markers to the system journal (issue #445),
   after updating lym there: `lym reed retile` in a hub with live panes, and whether the panes tile.

Cap: one run of each, no repeats.
The writer asks the operator for each run, waits for the output pasted back,
and commits a report of what was run, where, and what it answered.
The writer runs neither command itself and changes no code;
a failure becomes a bug note naming the output.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-13): Trial 2 is out of this run

Decision: Trial 2, lym reed retile on the domain-user machine osl46, is out of this run and deferred to user note kwinplace-retile-trial. The report covers trial 1 on this machine only.

Rationale: The run waited 44 hours on trial 2, which needs a machine the operator is not at; the operator chose to close the run on trial 1 (operator, 2026-12-13).

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - research-outcome-states-result-not-action (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
