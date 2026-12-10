## Goal

```markdown
Three fixes for lym's own Bolt commits and the dobby notices about them, in `internal/boardengine`, `internal/dobbyengine` and `internal/pawlengine`, and wherever lym commits in `_bolt` without a push.

## Push every commit lym makes in Bolt

Imported from [issue #431](https://github.com/Knatte18/loomyard/issues/431) and [issue #430](https://github.com/Knatte18/loomyard/issues/430).

On the quarry hub, 2026-12-10, five times between 08:49 and 17:03 CET with the board idle and no run in flight,
`_bolt` main stayed ahead of origin/main until the orch ran `lym board sync`.
The dobby posted `not yet on origin: the board, owed since <time> (30m), no pusher has tried it yet` each time.
The unpushed commits were only:

- `hub events: append`
- `lym: reconcile hub-wide config for build (<build> production <path>)`
- `lym: seed stencils (...)`

The board verbs push their own commits.
The hub-event append, the config reconcile after a new build and the stencil seed commit without a push and register no pusher,
so the push-owed watcher, which retries only a branch whose pusher retries it, leaves nobody to push them.
Hub pyt showed the same with `hub events: append` commits.
`internal/boardengine/events.go` calls `StartPusher` on a hub-event append, yet the commits still stayed local on quarry.

Every commit lym makes in `_bolt` reaches origin through the same async push the board verbs use,
or the push-owed watcher retries a branch that has no pusher.
Either way the orch is no longer woken every 30 minutes to run `lym board sync`.

Also seen: a `lym board sync` at about 09:50 left origin one commit behind the local tip,
though the local status read even with `origin/main` until a fetch.
Find out whether the sync pushed a stale tip, and fix it if so.

## The board's owed line names its way forward

The dobby's owed line for an entry no pusher has tried (`owedLine` in `internal/dobbyengine/pushsummary.go`) names no step.
For the board it names `lym board sync` as its way forward.

## Root-driven beam: describer and Beam-Await notices

A root-driven beam runs no dobby of its own, so no describer agent rewrites its change description after a member lands:
only a self-driven beam's dobby wires the describer.
The dobby that drives a root-driven beam already asks its landing; it runs the describer for it the same way.

Beam-Await's dobby-down notice for a root-driven beam (`internal/pawlengine/beamawait.go`) reads the driving dobby's liveness
but still names `lym beam start <beam>`, which refuses a root-driven beam.
It names the start of the worktree that drives it instead, in every Beam-Await notice that names `lym beam start`.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F7 (class decision, severity LOW, open in rounds 1)
  - dobbyengine-fabric-import-allowlist (class consistency, severity MEDIUM, open in rounds 1)
  - merge-danger-door-and-blast-radius (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-6fbab7 -->
- Ruled by arbiter on 2026-12-10, on finding F7, at round 1 at Code-Bouncer of run hub-events-commits-unpushed: Accept the one-time manual end of old-build board pushers that summary.md's To check by hand section describes. Pushers of this build and later exit once their binary is replaced, so no outside reaper is needed and no board note is filed.
<!-- /lym:ruling arbiter-r1-6fbab7 -->

<!-- lym:ruling parent-16fc96 -->
- Ruled by parent on 2026-12-10, on finding F7: Accept the one-time manual end of old-build board pushers that the change description's To check by hand section names; it happens once per deploy of this fix, so no task is filed.
<!-- /lym:ruling parent-16fc96 -->
