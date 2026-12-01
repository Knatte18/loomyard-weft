---
verdict: APPROVED
findings:
  - id: F1
    carries: F5
    severity: MEDIUM
    class: decision
    location: internal/dobbyengine/stopstall.go#readStopStall
    summary: The record frames issue 319 as a bug and the change description says this change addresses it, yet no commit of the range carries a Root-Cause trailer, and this part only detects and chases the stall while the render failure the record names as the root cause belongs to D2 and D3.
    fix: Leave the code as it is. The run's parent rules on it, and no added entry settles it yet. Either record the `No bug fixed` entry, since this part detects and chases the stall and removes no defect, or name the defect this diff removes so a commit can carry a Root-Cause trailer naming it.
prior:
  - id: F1
    status: resolved
    answer: ArbiterStrandLive passes an empty slug for a batten run, and LiveStrandsOf then matches the prime's two-segment `<shortname>:arbiter` strands, which the batten arbiter runs as since primeShuttle builds its runner over the prime's reed geometry (internal/battencli/drive.go primeShuttle). TestLiveStrandsOf has the empty-slug row. With the live-strand guard working, both the arbiter-stall and unsettled-halt guards can fire for batten runs.
  - id: F2
    status: resolved
    answer: Fixed differently, and the reason holds. readRunStall goes on without a stop stall when readStopStall fails on a stamped halt and the recorded stalls hold no arbiter or unsettled-halt stall, so the settle orch chase and the settle operator post are reached as before. Rows AStampedOrchHaltWhoseArbiterAttemptsDoNotReadIsStillChased, AStampedOperatorHaltWhoseArbiterAttemptsDoNotReadIsStillPosted and AFailedArbiterStrandReadLeavesAStampedHaltItsOrchChase pin it. TestSevereHalts_ARecordedArbiterStallKeepsItsMemoryThroughAFailedRead pins the kept memory.
  - id: F3
    status: resolved
    answer: TestBattenRunHalt and TestArbiterAttempts_BattenRun drive BattenRunHalt and ArbiterAttempts over real status, stop-record and attempt files in the prime, including the stop-key mapping to Row, HistoryLen and State and Settled from the envelope.
  - id: F4
    status: resolved
    answer: role-autonomy.md's Chases section now names the unsettled-halt stall after beam.halt_chase_min of awake time, the arbiter stall after the driver start grace, and batten-row halts chased the same way.
  - id: F5
    status: open
    answer: No added entry was recorded since the previous round, so the parent has not ruled; carried as F1.
  - id: F6
    status: resolved
    answer: The halt_chase_min comment now lists the unsettled halt, counted in awake time, and says the arbiter stall is chased after the driver start grace instead.
  - id: F7
    status: resolved
    answer: The unsettled key is `unsettled-<row>-<history length>-<repeats>`, built from LastRepeats for the child and the batten run alike, so a re-halt folded into the same entry between ticks gets a new key, no carry-over and its own chase. The StallState.Key comment matches.
  - id: F8
    status: resolved
    answer: Rows now cover the arbiter stall's precedence over a settle orch halt, its severe post under full, the unsettled stall's awake-time count and severe post, and the parent-decision suffix on the unsettled line, each with literal expected lines.
---

### [MEDIUM] Issue 319 has no Root-Cause trailer and no recorded ruling

**Location:** internal/dobbyengine/stopstall.go#readStopStall

**Issue:** Carried from round 1's F5, which is held by the parent.
The decision record names issue #319 a bug and the change description says this change addresses it,
but no commit of the range carries a `Root-Cause:` trailer.
The diff detects and chases an orphaned arbiter attempt; it does not remove the render failure the record names as the root cause, which D2 and D3 own.
No `Added after Discussion` entry has been recorded since round 1, so the finding stays open for the parent's ruling.

## Focus settlements

- `ArbiterStrandLive` and `LiveStrandsOf`: the batten run's arbiter runs in the prime's reed session, since `primeShuttle` builds its runner over `hubgeom.ReedGeometry(prime)`.
  Its strand name is the two-segment form, which `agentname.Parse` reads with an empty slug, and `ArbiterStrandLive` now passes an empty slug for a batten run.
  The lookup finds it, and both guards can fire for batten runs.
  Any live arbiter of the prime then holds a batten stall off; that errs toward no chase, as D4 asks.
- `readStopStall` on a failed read: a halt stamped `orch` or `operator` reaches the existing chase and severe post unless the recorded stalls hold an arbiter or unsettled-halt stall.
  In that case the recorded memory is kept whole, which also keeps any severe post already made.
  The one case it delays is a new operator-stamped halt read on the same tick as a failed read while the previous tick recorded a stop stall.
  The post then waits for the read to recover, and the memory is not lost.
- Reader tests: `BattenRunHalt` and `ArbiterAttempts` are driven over real files, including the stop-key mapping.
  `ArbiterStrandLive` has no test of its own.
  Its battenRun-to-empty-slug choice is covered only through `TestLiveStrandsOf`'s empty-slug row, so reverting that one line would break no test.
  This is below the BLOCKING bar an incremental round needs for a new finding, and a test there would need a reed session.
- Unsettled-halt key: settled as resolved under prior F7.
- Chases contract and `halt_chase_min` comment: each names every stall the diff chases.
  Each names `beam.halt_chase_min` for the halt, driver, question and unsettled-halt stalls, and the driver start grace for the arbiter stall.

## Observations outside this round's finding rules

- `_lym/landing/summary.md` still states the unsettled key as `unsettled-<row>-<history length>`, which the F7 fix made stale; the code builds `unsettled-<row>-<history length>-<repeats>`.
  The file is not in this round's changes list, so the incremental rule allows no new finding on it.
  The landing step should still correct it.
- `lym gate test ./internal/dobbyengine ./internal/battencli ./internal/shuttleengine` passed at tier0: 2583 passed, 0 failed.
