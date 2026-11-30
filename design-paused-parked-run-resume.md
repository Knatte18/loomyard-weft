# A paused parked run can be resumed

`paused-parked-run-resume` · Note · bug, dobby, tender

Depends on: [`dobby-parked-runs`](design-dobby-parked-runs.md)

## Seen

A parked run with a pause intent reads Paused above Parked.
The dobby's resume pass skips it, and `lym tender resume` refuses it as parked, so its way forward names a wait for a dobby that will not resume it.
`dobby-parked-runs` left this as it was (its Code-Review round 1, finding F5).

## Idea

`lym tender resume` on a paused parked run lifts the pause and leaves the run parked, so the dobby's resume pass takes it when its dependencies land.
