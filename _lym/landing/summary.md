# Parked runs: decode way forward, no hub slot, resumable when paused

A task can now start ahead of its dependencies by default, so parked runs come up in ordinary operation.
This change fixes three places where a parked run got stuck or blocked other work.

## A goto over an undecodable plan-ahead record

A `lym loom goto` that moved a parked run but could not clear its park mark named the same goto as its way forward.
When the plan-ahead record does not decode, in the working tree or at its last commit, that goto fails the same way every time.
`clearParkMarkAfterGoto` now gives a decode failure its own way forward.
It names the record's path, says to remove the record and commit the removal with `lym fabric commit`,
and then to run `lym loom goto --to Ahead-Check`, where Ahead-Check judges the run's dependencies afresh.
With the record gone from both the working tree and its last commit, the park-mark clear has nothing to clear and the goto succeeds.
Any other clear failure keeps the old way forward.
The corrupt-record row of `TestParkedGoto_OverRealHub` now asserts the new text.

## A parked run holds no hub slot

`battencli.HubSlots` counted another dobby's parked run against `beam.hub_max_runs`, so a run waiting on a dependency could hold back a start anywhere in the hub.
It now counts parked runs by the slot rule `beam.max_runs` already uses.
A parked run holds no slot while a dependency of its entry is pending,
and it holds none after that while neither its batten nor its child driver lock is held.
That rule is now one function, `dobbyengine.ParkedHoldsNoSlot`.
The hub count judges each run from its records and reads its locks only when it is parked with nothing pending.
If those reads fail, the run is counted and one Warn is logged, so a read failure never frees a slot.

`resumeParkedRuns` used to check only `beam.max_runs`.
It now reads `Deps.HubSlots` once, when a resume is about to go ahead.
Each resume takes a slot under `beam.hub_max_runs`, and the pass waits while that cap is full.
It uses the same `hubCapHolds` check and the same once-per-episode read-failure log as the start step.

## A paused parked run can be resumed

A parked run with a pause intent or a covering pause reads Paused above Parked.
The dobby's resume pass skips a paused run.
`lym tender resume <slug>` set the pause aside before the act rule decided, so the run then read Parked and was refused as parked.
Its way forward was a wait for a dobby that would never resume the run.
The resume's verdict now also sets the park aside when a pause intent or a covering pause holds the run.
The resume then lifts the pause and leaves the run parked, and the dobby's resume pass takes it once its dependencies land.
A parked run that no pause holds is still refused as parked, since the resume has nothing to lift.

## Design decisions

- The decode way forward removes the record instead of restoring it from git:
  a restore brings back the same bytes when the last commit is the broken copy, and removal works whichever copy fails.
- A parked run paused only by its shed state, with no pause intent and no covering pause, is still refused as parked.
  The resume clears only the pause intent and the pause entries, so setting the park aside there would report success without freeing the run.

## Tests

- `TestParkedGoto_OverRealHub`: the undecodable-record row asserts the record's path, the removal and its commit, and the goto to Ahead-Check.
- `TestHubSlots`: a parked run with a dependency pending is left out; one that nothing resumes is left out; one whose child driver lock is held counts.
- `TestParkedRuns`: a resume takes a slot under `beam.hub_max_runs` and waits once the hub is full.
- `TestResumeVerdict`: a parked run with a pause intent or a covering pause acts; one that no pause holds is refused as parked.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
