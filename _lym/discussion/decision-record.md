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
