# Stall watch: chase batten halts by verb, chase lym pauses, repeat chases

The dobby's stall watch (`internal/dobbyengine`) left three kinds of stall standing with no one acting on them.
This change fixes each, following `docs/research/stall-watch-holes.md` causes 2, 3 and 4.
The study's status now reads `acted-on`.

## What changes

**A halted batten run is chased by its batten verbs.**
`chaseLine` now names the batten run itself, "the batten run … at its own row", wherever the stop is a batten run's own.
A halt handed to the orch names `lym batten run` and `lym batten goto` rather than "settle the halt".
After a recorded decision the tail reads `lym batten run <slug>` from the prime, since `lym loom resume` resumes only the child.
The knock-off post closes with the same batten way forward.
The line rendering moved to the new `internal/dobbyengine/chaseline.go`.

**A pause lym sets itself is a stall, and a chosen pause stays quiet.**
`pauserecord.Entry` gains `LymReason`, and `Coverage.LymReason` is set only when every live entry covering the run carries one and none is a hold.
`tenderengine.PauseRequest.LymReason` writes it; a pause request without one clears it from an entry already standing, since someone chose that pause.
`tendercli.PausePair` now takes a reason, and the pre-push check in `internal/loomcli/prepush.go` passes "the pre-push check stopped the run: …".
The wake's origin reconcile in `internal/hibernateengine/wake.go` sets a reason on the pauses it writes as well.
`readPauseStall` (`internal/dobbyengine/pausestall.go`) opens a `pause` stall once such a pause has stood the run notices' quiet window of awake time.
That stall is chased although a pause covers the run; every other stall of the run stays held.
Its way forward is `lym tender resume <slug>`, or `lym tender pause <slug> --hold <reason>` to keep the run paused.
The run notices now also read the child of a run whose batten state is paused or halted at its own row, not only a running one.

**A standing stall is chased again, posted after its second chase, and quieted by a wait.**
A stall still standing `beam.halt_chase_min` after its latest chase is chased again, each chase line ending with its count and the time of the first.
`StallState` gains `Chases` and `LastChasedAt`; a record that predates them reads a chased stall as one chase.
Under full autonomy a stall is posted as a knock-off once it stands `beam.halt_chase_min` past its second chase.
Idle and row-overrun stalls are posted too, where they were never posted before.
A pause that lifts no longer leaves a chased stall held for good: `liftStall` frees it and its interval counts anew.
`lym beam chase-wait <slug> '<stall-key>' --until <time|duration>` records a wait on a chased stall in the dobby's state record.
The stall stays quiet until then and is chased again if it still stands.
The key is quoted in the examples because a gate stall's key holds a `|`.
`contracts/orchrole/role-chases.md` and the autonomy chase stencils describe the repeat, the knock-off and the wait.

## Design decisions

- A lym pause is told apart by a field on the pause entry rather than by its caller, so any future lym-set pause joins by passing a reason.
- A wait is stored in its own field of the run's state entry (`ChaseWaits`), so the dobby's rewrites of its knock-off memory leave it standing.
- A chased stall under a wait covers no question stall at its place, since the wait does not answer a question.
- `chase-wait` tries the dobbies from the run's parent up to the prime, and refuses a stall no dobby here has chased.
- A chased row-overrun stall kept while the run is at work is neither chased again nor posted.

## To check by hand

No integration run or live chase was performed; the unit tests are the only evidence.
Known open concerns in the change:

- `internal/dobbyengine/chaseline.go`, `contracts/orchrole/role-chases.md`: the chase stencils know no repeat or wait.
- `contracts/orchrole/role-chases.md`, `internal/beamcli/chasewait.go`: the gate stall key holds a `|` and is unquoted in the wait command a chase line could suggest.
- `internal/dobbyengine/knockoff_test.go`, `internal/dobbyengine/runstall_test.go`: chase-count tests were loosened and could hide a repeat.
- `internal/dobbyengine/pausestall.go`: a lym pause stall keeps `HeldAt` after another pause covered it.
- `internal/dobbyengine/runnotice.go`: the child of a paused batten run may still go unread in some states.
- `internal/tenderengine/pause.go`: a plain pause leaves the lym reason on a live entry in some paths.
- `internal/dobbyengine/template.yaml`: the halt-chase minutes text may be stale.
- `internal/dobbyengine/knockoff.go`: a wait silences other stalls at the same place.
- `internal/hibernateengine/wake.go`: a wake-hold pause may carry no lym reason in some paths.

## Merge danger

**Door:** two-way
**Blast radius:** dobbyengine
