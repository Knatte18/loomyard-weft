## Goal

```markdown
When an orch left in its pane is resumed and the session refuses the resume only at its first turn end, the watcher restarts it through OrchRestart.Fresh with an empty launchNote. The orch then comes back without the note that tells the operator how to end a beam or the hub. To carry the note there, the watcher has to know that the session it replaces came from an exit relaunch. A closure variable in internal/orchcli/watch.go does not survive the watcher's re-exec onto a new binary, so a durable form needs a new orchengine.State field, and ResetForFreshLaunch must decide whether to keep or clear it. The run left this out because the board entry asks only for the note on the exit relaunch's own launch.

The arbiter of run orch-exit-resumes left this work outside the run when it ruled finding F1 of round 1 at Code-Bouncer: Accept the gap. The exit note joins the exit relaunch's resume and its missing-transcript fresh fallback, as the board entry asks. The watcher's later fresh restart after a refusal seen at the first turn end stays the shared existing path and carries no note, as before this change.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - exit-relaunch-mark-survives-new-session (class design, severity MEDIUM, open in rounds 1)
  - relaunch-dispatch-on-mark-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
