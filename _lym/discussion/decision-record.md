## Goal

```markdown
## A raddle task never waits on another task

The raddle task tmux-verbs-outside-tent stood waiting on another task, first area-network-policy and then tent-creel-dobby (2026-12-11).
Raddle only splits a decision record into tasks and reads the board as it stands, so it never needs to wait on anything (operator, 2026-12-11).
The orch set the wait because lym tells it to:
the `ly:board` skill says to give a Sketch dependencies in its promotion,
and `contracts/stencils/autonomy/autonomy-kind-notice.md` says to promote a landed Sketch with `depends_on` on the tasks that change its packages.

Fix: a Sketch promotes with no `depends_on`, and the board refuses one on a `raddle` task.
The waits go on the parts raddle files, as its proposal already sets them.
Drop the two texts that ask for it.

## A render failure after the save is reported as saved with a warning

`boardCriticalSectionRollingBack` checks the render and its file names before `store.Save`, but `RenderToDisk`'s file writes still run after the save.
A disk failure there, such as a full disk, returns an error for a write whose board.json and decision records already changed,
and a retry then meets "already exists" or "not found".

Fix: return the saved write's result with a render warning instead of an error when `RenderToDisk` fails after the save.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity LOW, open in rounds 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-38217f -->
- Ruled by arbiter on 2026-12-11, on finding F3, at round 1 at Code-Bouncer of run board-raddle-wait-render-warn: Accept the gap: the logger.Warn on stderr and in the trace for a saved write whose render failed meets the goal's render warning. The run's next round keeps it as it stands and does not build the warning into write reports.
  Follow-up work outside the run, filed as the board note board-raddle-wai-followup-38217f (Carry the board's post-save render warning in write results).
<!-- /lym:ruling arbiter-r1-38217f -->

<!-- lym:ruling parent-c534b8 -->
- Ruled by parent on 2026-12-11, on finding F1: Accept the stderr-only render warning, as arbiter ruling arbiter-r1-38217f did; the report-carried warning stays in board-raddle-wai-followup-38217f.
<!-- /lym:ruling parent-c534b8 -->
