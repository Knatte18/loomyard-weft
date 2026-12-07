## Goal

```markdown
## What was seen (2026-12-07)

On 2026-12-06 a darn writer amended a commit its pusher had already pushed.
The branch and origin diverged, the pusher paused the run, and no commit of that run reached origin for about three hours.
`paused-run-commits-unpushed` keeps a run's pusher going under a pause and adds an alarm to the orch,
but a diverged or origin-ended branch still stops that run's pushes.

## Operator decision (2026-12-07)

Nothing may stop a run's commits from reaching origin: halting sync is an extreme weakness, since work off origin can be lost.
A divergence raises an alarm; it never stops pushes and never pauses the run.

## Work

- On a diverged or origin-ended branch, the pusher pushes the local tip to a rescue branch on origin,
  named from the branch and the time, and keeps it current each cycle until the divergence is settled.
- It never forces the run's own branch and never pauses the run for this.
- The orch alarm names the rescue branch and the way to settle the divergence.
- Any other place where a pusher declines to push (a hub pause, a Bolt hold, a hand-over) is listed,
  and each one either keeps pushing or is shown to keep the commits on origin another way.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - beam-pairs-keep-sync-halt (class design, severity MEDIUM, open in rounds 1, 2)
  - gate-exemption-passes-hibernate-pause (class consistency, severity MEDIUM, open in rounds 1, 2)
  - non-pusher-checks-still-pause (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling parent-524fb4 -->
- Ruled by parent on 2026-12-07, on finding F6: Option (b): build the rescue for beams too; operator decision 2026-12-07 in the entry: nothing may stop sync, so no beam carve-out.
<!-- /lym:ruling parent-524fb4 -->

<!-- lym:ruling parent-a59f97 -->
- Ruled by parent on 2026-12-07, on finding F7: Option (b): the non-pusher pre-push check stops its push without pausing when the verdict names sides to rescue; operator decision 2026-12-07: a divergence never pauses the run.
<!-- /lym:ruling parent-a59f97 -->

<!-- lym:ruling parent-faa516 -->
- Ruled by parent on 2026-12-07, on finding F8: Option (a): accept that a push may be cut by a suspend and is retried after wake; narrower reading, and a held pusher would stop sync.
<!-- /lym:ruling parent-faa516 -->

<!-- lym:ruling arbiter-r1-00263c -->
- Ruled by arbiter on 2026-12-07, on finding F6, at round 1 at Code-Bouncer of run sync-never-stops: Option (b): build the rescue for beam pairs. TargetRefused reads fabricengine.PairRefusalStands for every pair, beam pairs included, and parentPushState (internal/loomcli/landingdeps.go) reads a beam parent's full refusal set through fabricengine.RefusedPushStands so a landing still sees the refusal; add test rows for the beam case and drop the beam carve-out from the change description.
<!-- /lym:ruling arbiter-r1-00263c -->

<!-- lym:ruling arbiter-r1-c9d42d -->
- Ruled by arbiter on 2026-12-07, on finding F7, at round 1 at Code-Bouncer of run sync-never-stops: Option (b): in guard (internal/loomcli/prepush.go), a non-pusher check whose verdict names sides to rescue stops its push without pausing the run and posts the stop as stopped, not paused; the pull request record's push keeps its commit local, PR-Review's task push halts its step as a stopped push does, and the pusher rescues both tips. Update the docs, tests and the change description's design decision to match.
<!-- /lym:ruling arbiter-r1-c9d42d -->

<!-- lym:ruling arbiter-r1-d792a3 -->
- Ruled by arbiter on 2026-12-07, on finding F8, at round 1 at Code-Bouncer of run sync-never-stops: Option (a): keep every non-board pusher exempt from all hub pause entries. A push in flight is already marked, so hibernate waits it out; a push started between hibernate's confirmation and the suspend may be cut and is retried after wake. Holding pushers under the hibernate's entry is rejected because a wake with resume_on_wake false keeps that entry live and would hold pushes indefinitely. Name this in the change description's design decisions and the exemption's doc comment; no code change.
<!-- /lym:ruling arbiter-r1-d792a3 -->
