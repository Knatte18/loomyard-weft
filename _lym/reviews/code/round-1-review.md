---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: lens:code-scope
    location: internal/shedverbs/loopwait.go#writeBeat
    summary: "The beat records whether an --until-stop waiter is alive, not whether the llm driver strand is. While the driver handles a stop it reads a live driver as dead after 90s, so probe passes resume, and a late strand that dies before running a waiter is never revived."
    fix: "The parent chooses one of two options. (a) Accept the waiter-scoped beat. The parent records a ruling with `lym loom decision rule` that the board entry's live-or-dead record may be the waiter's beat, with passes skipped only while a waiter runs and for DriverBeatStale after it. (b) Build a record the driver session writes for its whole life, including while it handles a stop, and have DriverBeatLive and strandSeenSinceNone read that record in place of the waiter's beat. The writer of (b) is unverified: the driver session's hook events are one candidate, but this review did not read whether any lym hook runs per event in a driver session. The fixer cannot build (b) without that ruling, since the record's Decisions section is empty and names no writer."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/passes.go#RunView.ChildDriving
    summary: "Changed comments claim more than the beat shows. They say the loop waiter keeps the beat live between an llm driver's steps, which is false while the driver handles a stop. They also say the waiter always runs in the driver's own session, which is false for a brokered loom-step."
    fix: "Reword each claim to what the beat shows: that a process ran the run's --until-stop waiter within DriverBeatStale. In internal/dobbyengine/passes.go (RunView.ChildDriving) and internal/battencli/dobbyreads.go (childDriving), drop the claim that between two steps the waiter keeps the beat live, and state that the beat is live only while a waiter runs and for DriverBeatStale after it. In internal/shedverbs/doc.go, internal/shedrun/paths.go (DriverBeat), internal/battenshed/innerrun_haltquiet.go (DriverBeatLive) and internal/battenshed/doc.go, replace \"runs in the driver's session\" and \"to tell a live llm driver\" with wording that names the process running the waiter, which for a tented driver is the strand broker (internal/loomcli/brokerrun.go runBrokeredLoomStep). If F1 is settled by option (b), rewrite these comments for the new record instead."
  - id: F3
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/battenshed/innerrun_haltquiet.go#DriverBeatLive
    summary: "A beat dated after now, as after a wall-clock step back, reads live until the clock passes it, so a dead driver's passes can be held off for longer than DriverBeatStale."
    fix: "In DriverBeatLive, compute age := now.Sub(at) and return age > -shedverbs.DriverBeatStale && age < shedverbs.DriverBeatStale, so a beat more than DriverBeatStale in the future reads as not live."
---

### [BLOCKING] The beat tells a live waiter, not a live driver strand

**Location:** `internal/shedverbs/loopwait.go#writeBeat`, written from `runUntilStop` and `waitLoopEnvelope`, and read by `internal/battencli/dobbyreads.go#childDriving` and `internal/battenshed/innerrun_haltquiet.go#strandSeenSinceNone`.

**Issue:**
The board entry asks for one thing first: a record, readable without a process, that tells a live llm driver strand from a dead one.
The beat is written only inside the `--until-stop` waiter.

Inside a loop, the run lock (`spec.go:157`, which shedengine holds around each Step) is free only in the gaps between child steps, which are short.
So the phase where a live driver costs a three-process pass at every probe tick, 30s by default, is the time the driver spends handling a stop.
No waiter runs in that phase.
After `DriverBeatStale` (90s), `childDriving` reads the live driver as not driving, and every probe tick gives the pass again, as before the change.
The change description concedes this in its first design-decision bullet: "Between two loop runs, while the driver handles a stop, no waiter runs and the beat goes stale."
The change description also opens by saying the change "fixes both".

The halt part has the same reach.
A driver strand that comes up in a halt and dies before it runs `--until-stop` writes no beat.
`strandSeenSinceNone` then reads the `none` marker as spent, and that strand is never revived.

The record has no ruling and no `Added after Discussion` entry that accepts the narrower signal.
Building a driver-wide record needs a writer the record does not name, so the parent decides.

### [LOW] Changed comments overstate what the beat shows

**Location:** `internal/dobbyengine/passes.go#RunView.ChildDriving`, `internal/battencli/dobbyreads.go#childDriving`, `internal/shedverbs/doc.go`, `internal/shedrun/paths.go#DriverBeat`, `internal/battenshed/innerrun_haltquiet.go#DriverBeatLive` and `internal/battenshed/doc.go`.

**Issue:**
`RunView.ChildDriving` says: "A step of an llm driver holds the run lock, and between two of its steps that driver's loop waiter keeps the beat live."
`childDriving` says the same.
Between two loop runs no waiter runs, so the beat goes stale there.

`DriverBeat`, `DriverBeatLive` and the shedverbs package doc say the waiter runs in the driver's session.
`runBrokeredLoomStep` (`internal/loomcli/brokerrun.go:263-277`) runs a tented driver's waiter in the strand broker over the spec `loopSpecFor` arms with `BeatPath`, so that beat vouches for the broker request.
The broker case does no harm: its waiter runs only while the loop runs, and its beat holds passes off for at most `DriverBeatStale` after the waiter ends.
The claim is still false as written.

### [NIT] A future-dated beat reads live

**Location:** `internal/battenshed/innerrun_haltquiet.go#DriverBeatLive`

**Issue:**
`now.Sub(at) < shedverbs.DriverBeatStale` is true for any `at` after `now`.
After a wall-clock step back, a dead driver's last beat holds off probe passes until the clock passes the beat's time plus `DriverBeatStale`.
That can be longer than 90s.

## Rejected

- code-correctness, LOW: a late strand that stays live keeps the halt not quiet, so it gets a pass at every probe tick. This is the contract's intent ("like one the halt began with"). A halt whose strand was live at its first pass writes no marker and is never quiet either, so the diff adds no cost that halt lacks.
- Handler check of the `Loosened-Check:` trailer on 778e1fa7d: no finding. The allowlist's own header admits a genuine new dependency. `go list` shows `internal/shedverbs` imports neither `internal/lymcwd` nor `internal/shedrun`, and `internal/sheddriver`, already allowed, imports `internal/shedverbs`, so the Told-Geometry Invariant the test guards is unchanged.
- Handler check of test reach: the live-beat branch of `childDriving` and the stale bound of `DriverBeatLive` have no test of their own. A wrongly skipped probe pass lands no wrong code, loses no data and corrupts no record, so under the test-economy rule a missing single-case test is no finding. The changed waiter test fails if `waitLoopEnvelope` stops writing the beat before each look. The two `HaltQuiet` rows pin both sides of `strandSeenSinceNone`.
- Handler check of the merge danger: a `two-way` door holds. The beat is a new `.lym` cache file that an older binary ignores. No config meaning, board format or pushed data changes. `dobby` covers what the diff can break: the dobby's probe passes and the halt passes it gives.
