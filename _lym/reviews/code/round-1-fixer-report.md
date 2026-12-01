---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed change returned ok true with no stall on a failed read of any stamped halt. A fork showed that drops a recorded arbiter or unsettled-halt stall's memory, so one transient failed read re-chases and re-posts it. readStopStall keeps ok false on a failed read, and readRunStall lets a stamped halt go on without a stop stall only when the run's recorded stalls hold no arbiter or unsettled-halt stall."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

# Burler fixer-report, code review round 1

F5 is a `decision`-class finding held by the parent, so it is left out.

## What changed

- F1, `7de68330f`: `ArbiterStrandLive` in `internal/battencli/dobbynotice.go` looks up the prime's own strands, by an empty slug, for a batten run, and its doc says any live arbiter of the prime counts.
  The `LiveStrandsOf` doc in `internal/shuttleengine/livestrands.go` says an empty slug selects the prime's own strands.
  `TestLiveStrandsOf` gained the row `AnEmptySlugSelectsThePrimesOwnStrands` and a `slug` column.
- F3, `0d8b36d04`: `TestBattenRunHalt` and `TestArbiterAttempts_BattenRun` in `internal/battencli/dobbynotice_test.go` read a prime built on disk, with its status, stop record, attempt and envelope written through the real writers.
  `ArbiterStrandLive` has no unit test: it needs a live reed session, and its change is covered by the `LiveStrandsOf` row.
- F2, F7, F8, `ea2658c75` and `0c808c13a`:
  - F7: the unsettled key is `unsettled-<row>-<history length>-<repeats>`, with its `StallState.Key` doc in `severe.go` and every expected key in `TestSevereHalts_UnsettledHalt` updated.
  - F2, as fixed differently: `readRunStall` in `severe.go` reads a failed `readStopStall` as no stop stall for a halt stamped with a settle value, unless `holdsStopStall(recorded)`.
    Rows `AStampedOrchHaltWhoseArbiterAttemptsDoNotReadIsStillChased`, `AStampedOperatorHaltWhoseArbiterAttemptsDoNotReadIsStillPosted` and `AFailedArbiterStrandReadLeavesAStampedHaltItsOrchChase` pin it,
    and `TestSevereHalts_ARecordedArbiterStallKeepsItsMemoryThroughAFailedRead` pins the recorded stall's memory.
  - F8: rows for the arbiter stall's precedence over a settle orch halt, its severe post under full, the unsettled stall's awake-time count and its parent-decision suffix.
- F4, `ed85c3cef` and `590ac97d4`: the Chases section of `contracts/orchrole/role-autonomy.md` names the unsettled-halt stall, the arbiter stall and batten-row halts.
  `docs/research/orch-unattended-rules.md`, which listed the same three stalls, got a line saying the dobby later chased the other two.
- F6, `ebb8b07be`: the `halt_chase_min` comment in `internal/dobbyengine/template.yaml` names the unsettled-halt stall, counted in awake time, and the arbiter stall's driver start grace.
  The `HaltChaseMin` comment in `config.go` lists no stalls, so it is unchanged.

A later gate repair rewrote the `ArbiterStrandLive` doc comment in `internal/battencli/dobbynotice.go` as one sentence per line, so none wraps mid-sentence.
No code changed.

## Red-checks

All checked with `lym gate test --tier tier0` over the package, with the code broken and restored by edit; `git diff` was empty after each restore.

- `TestLiveStrandsOf/AnEmptySlugSelectsThePrimesOwnStrands`: failed, got none, with `name.Slug == ""` added to the skip condition.
- `TestBattenRunHalt/ABlockedRunReadsTheFactsOfItsHaltEntry` and `AnUnreadableStopRecordIsAnError`: failed, empty reading and no error, with `BattenRunHalt` reading the stop record under another run id.
- `TestArbiterAttempts_BattenRun` rows with an attempt: failed, a wrong `Row`, with the reader mapping `Row` from the stop key's state.
- `TestSevereHalts_ArbiterStall` rows `AnOrphanedAttemptBesideAHaltStampedOrchIsChasedAsTheArbiterStall`, `UnderFullTheArbiterStallIsPostedOneIntervalAfterItsChase` and `AFailedArbiterStrandReadLeavesAStampedHaltItsOrchChase`:
  failed, with the arbiter case of `readRunStall` disabled, the arbiter case of `stallPostLine` replaced, and a failed read returning ok false.
- `TestSevereHalts_UnsettledHalt` rows `AMachineSleepCountsNothingTowardTheInterval`, `AParentDecisionAfterTheHaltNamesLymLoomResume` and the two `ArbiterAttemptsDoNotRead` rows, and the key rows:
  failed, with wall time counted for the unsettled stall, the suffix disabled, a failed read returning ok false, and `LastRepeats+1` in the key.
- `TestSevereHalts_ARecordedArbiterStallKeepsItsMemoryThroughAFailedRead`: failed, a second chase line, with `holdsStopStall` always false.

## Disputed

None.

## Deferred

None.

## Rulings

None.

## Self-check

- fix-code-correctness, MEDIUM: a failed read of a stamped halt dropped a recorded arbiter stall's memory — fixed-differently, as F2's entry says.
- fix-affected-set, LOW: `docs/research/orch-unattended-rules.md` listed the three old stalls — fixed, with the line named under F4.
- fix-consistency: no findings.
- fix-proposal: no findings.
