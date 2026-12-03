---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shedarbiter/call.go#settleExisting
    summary: A strandless marker of the same attempt is read as not owned, so a usage-limit extension moves the attempt record's deadline but not the marker's, and the circling verbs end the arbiter's hold while the call still attaches for the extended remainder.
    fix: "In settleExisting (internal/shedarbiter/call.go), pass `markerFound && marker.Attempt == attempt.Number` as extendDeadline's writeMarker argument instead of markerOwned, so an extension rewrites the marker with the attempt's strand and the new deadline. extendDeadline already returns early on an empty guid, so a marker whose attempt has no strand either is left unchanged. Keep markerOwned as it is for the strand choice and the switch. Optionally add a TestCall_Rerun row writing ArbiterMarker{Attempt: 1, Deadline: attempt.Deadline} (no strand) over an attempt record with StrandGUID set, usageLimitWait 5m and deadlineIn -1m, with wantExtendedMarker true; unverified that such a row fails on the current code other than by reading the marker deadline at the attach."
  - id: F2
    severity: LOW
    class: decision
    origin: lens:code-affected-set
    location: internal/battencli/wire.go#arbiterInFlightFrom
    summary: The batten notice hold (arbiterHolds in internal/battenshed/notice.go) still misses a running arbiter for as long as Shuttle.Start blocks, because the strandless marker matches no live reed row; not a regression, but the same cause the diff fixes for the circling verbs, outside the board entry's scope.
    fix: "Leave the code as it is; this is the run's parent's choice. Either accept the gap for this task and have the parent file a board note for the notice hold (arbiterInFlightFrom reads Alive only when a live row carries marker.StrandGUID, so a marker with no strand never holds the notice), or widen the task to make arbiterInFlightFrom treat a strandless marker before its deadline as alive."
  - id: F3
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/shedarbiter/doc.go:18
    summary: The package doc says the marker stands until the call's envelope is written, but a failed record whose strand was stopped removes it with no envelope, and an exit whose stop fails leaves it standing with no envelope.
    fix: "Replace internal/shedarbiter/doc.go lines 18-20 with: `// The in-flight marker stands from before the agent starts until the call settles the stop,` / `// so a verb that admits one settler per stop sees the hold from the agent's first command.` / `// A start that fails removes it, as does a failed record of a strand the call stopped;` / `// a call that cannot stop its arbiter leaves it standing until its deadline.`"
---

The diff makes the change the board entry asks for.
The marker path written by `settleFresh` (`shedrun.ArbiterMarker(location, runID)` in `internal/loomcli/arbiter.go` and `internal/battencli/drive.go`) is the one `settlerRefusal` reads.
`settlerRefusal` (`internal/loomcli/circling.go:253`) reads only `found` and `Deadline`, so the strandless marker admits the arbiter's own verbs and refuses other callers from before the agent's first command.
Nothing removes the marker while the agent runs except `finish`, which runs after `Wait`.
The `Root-Cause:` trailer of 160b9f6e0 names the write-after-Start ordering, which the diff removes.
The summary's causal claims match the code; its trace timestamps are the writer's account and are not checked here.
The two-way door and the `arbiter` blast radius hold: the marker keeps its JSON shape and is an untracked, ephemeral file.

### [LOW] Usage-limit extension leaves a strandless marker's deadline behind

**Location:** `internal/shedarbiter/call.go#settleExisting`

**Issue:** When the marker has no strand but the attempt record does, as after a crash between the two writes of `recordStartedArbiter` or after a failed marker write followed by a failed stop, `markerOwned` is false and `extendDeadline(&attempt, guid, false)` rewrites only the attempt record.
The call then attaches until the extended deadline, while `settlerRefusal` judges the old marker deadline and refuses the arbiter's own `circling accept` or `continue` once it passes.
The window is narrow, but it is the refusal this task removes.

### [LOW] The notice hold stays blind to an arbiter whose start has not returned

**Location:** `internal/battencli/wire.go#arbiterInFlightFrom`

**Issue:** `arbiterInFlightFrom` reports `Alive` only for a live reed row carrying `marker.StrandGUID`.
The marker `settleFresh` now writes before `Start` has no strand, so `arbiterHolds` (`internal/battenshed/notice.go:387`) holds no parent notice while `Start` blocks, which the commit message says can be the whole session.
Before the diff there was no marker in that window, so nothing regresses; the board entry asks only about the circling verbs, so the choice to widen is the parent's.

### [NIT] doc.go overstates when the marker goes

**Location:** `internal/shedarbiter/doc.go:18`

**Issue:** "stands ... until the call's envelope is written" does not cover the record-failure exit at `call.go:342`, which removes the marker with no envelope, nor exits whose stop fails (`call.go:340`, `call.go:409`), which leave it standing with no envelope.

## Rejected

- code-tests MEDIUM, no test for a strandless marker in `settleExisting`: a regression there turns a hand-on into a refused call that the driver hands back to the run's parent (`internal/sheddriver/drive.go:830-840`); it loses no data and corrupts no record, so under the rubric's test-economy bullet a missing single-case test is no finding.
- code-correctness NIT, pre-start marker write returned without a way forward: its sibling writes in the same function (`WriteArbiterAttempt` and the prompt write at `call.go:318-322`) return the same way, and the driver wraps every `Judge` error in its own hand-back.
- code-correctness finding 2 is merged into F2.
