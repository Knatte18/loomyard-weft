## Goal

```markdown
Two fabricengine gaps left by the closed-area runs, built in one run.

## Detect a _tenter/ change at the Bolt pull

A Bolt pull that brings in a change to `_tenter/` is caught only at the next launch's or restart's tenter check start
(`Runner.checkTenterStart` in `internal/shuttleengine/tenter.go`), which refuses and stops with `tenter approve` as the way forward.
Running sessions keep the policy approved at their start.

Give fabricengine's Bolt pull paths (`Pull` and `PullThenCommitWritten`) a changed-paths result.
Each pull caller reads it above fabric and, when the `_tenter/` directory changed,
tells the orch the tenter approve line, so lym stops cleanly with the approval as the way forward.

## No detached pusher inside a tent

`fabricengine.SpawnDetachedPush`, which a fabric commit and a status push call, starts a detached pusher with no check for a tent.
A lym verb a tented agent runs that commits records through fabric so starts a pusher inside the tent, where it ends with the session.
The board and run pushers already start none inside a tent (`tenting.Inside`) and leave the start to the dobby tick.

Give `SpawnDetachedPush` the same check: return nil inside a tent, so the dobby tick or the next unconfined push carries the commits.
`internal/tenting` imports nothing above fabric, so fabricengine may import it; the test fits a fabric broad flow test.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-11): Detect a _tenter/ change in the dobby tick, not in every Bolt pull caller

Decision: Neither (a) nor (b). The dobby tick compares the content of Bolt's _tenter/ against the state it last saw, kept in a machine-local record under .lym/, and when it changed posts the tenter approve line to the prime orch once per change. fabricengine's pull paths get no changed-paths result, and no pull caller, boardengine, hubreconcile or fabriccli included, gets a notice seam. The second half needs only the fabricengine test of SpawnDetachedPush under tenting.Inside, since 78bfa8cbb built the check.

Rationale: One check in one place sees a _tenter/ change whichever pull brought it, board writes included, without threading a result through every caller or crossing the fabric and orchroute boundaries; this is the narrowest cut that still covers every real case.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-69c39d -->
- Ruled by arbiter on 2026-12-11, on finding F3, at round 1 at Code-Bouncer of run tenter-config-di-followup-606710: Option (a). Keep the silent first-read baseline, since the record posts only on a change from the last-seen state. The fixer adds one sentence to watchTenterPolicy's doc comment and one to the tenter policy watch section of internal/dobbyengine/doc.go, saying a change made before a machine's first read shows only at the next launch's or restart's refusal.
<!-- /lym:ruling arbiter-r1-69c39d -->
