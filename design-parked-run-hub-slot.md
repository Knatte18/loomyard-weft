# A parked run holds no hub slot, and its resume takes one under both caps

`parked-run-hub-slot` · Note · bug, dobby, batten

Depends on: [`dobby-parked-runs`](design-dobby-parked-runs.md)

## Seen

`battencli.HubSlots` counts a parked run against `beam.hub_max_runs`, so a run waiting on a dependency blocks a start across the hub.
The dobby's resume of a parked run (`resumeParkedRuns`) checks `beam.max_runs` but not the hub cap.
`dobby-parked-runs` left both as they were (its Code-Review round 1, finding F5); the orch added the rule to its entry after its Discussion, so its decision record lacks it.

## Idea

A parked run holds no slot under `beam.hub_max_runs`, as it holds none under `beam.max_runs`.
A resume of a parked run takes a slot under both caps, and waits when either is full.
