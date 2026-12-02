# Close three gaps around a parked run: an undecodable plan-ahead record, the hub slot, and a paused parked run

`parked-run-gaps` · Task · bug, loom, dobby, batten, tender

Depends on: [`implement-row-name`](design-implement-row-name.md), [`loom-stop-races`](design-loom-stop-races.md)

## Why now

Since `6273c5df0` the dobby starts a task ahead of its dependencies by default, so parked runs arise in ordinary operation.
Three gaps around a parked run were left open by `dobby-parked-runs` and `parked-run-state`.

## A parked goto with an undecodable plan-ahead record

`parked-run-state` (`1aa403c9f`) left its Code-Review finding F8 open:
when the working plan-ahead record does not decode, every goto fails after its move with the way forward "run the same goto again".
That goto fails the same way until the record is repaired, and `TestParkedGoto_OverRealHub` asserts that text for exactly this case.

Give the decode failure its own way forward that names the record's path and how to repair it, or remove it so Ahead-Check takes it again,
and change the corrupt-record row of `TestParkedGoto_OverRealHub` to assert it.

## A parked run holds no hub slot

`battencli.HubSlots` counts a parked run against `beam.hub_max_runs`, so a run waiting on a dependency blocks a start across the hub.
The dobby's resume of a parked run (`resumeParkedRuns`) checks `beam.max_runs` but not the hub cap.

A parked run holds no slot under `beam.hub_max_runs`, as it holds none under `beam.max_runs`.
A resume of a parked run takes a slot under both caps, and waits when either is full.

## A paused parked run can be resumed

A parked run with a pause intent reads Paused above Parked.
The dobby's resume pass skips it, and `lym tender resume` refuses it as parked, so its way forward names a wait for a dobby that will not resume it.

`lym tender resume` on a paused parked run lifts the pause and leaves the run parked, so the dobby's resume pass takes it when its dependencies land.
