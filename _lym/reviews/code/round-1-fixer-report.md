---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The premise holds, but the proposed unconditional skip would also take the retry from the prompt-driven driver, which has no rule table and whose stencil (contracts/stencils/shed/shed-template-driver.md, Error and interrupted stops) relies on the loop's re-step; agent-start had that retry before this change. The loop now skips it only where the arming module says the driver settles the class (LoopSpec.LeavesToDriver): a Go-seeded loom run, and batten."
  - id: F2
    disposition: fixed-differently
    reason: "Returning no class for every error stop at a blocked run left a bounded-class error with no retry from the loop or the table, since F1 removes the loop's. Only the Stuck cause is now limited to verdict stops; an error stop reads its transient class."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "The rows at burlerfix_test.go:239 are passed fixes (TestBurlerFixProducer_Call_FinishedFixIsRecorded), which carry no gate-attempts cause, so the assertion would fail there. It is added to the failed-gate rows' branch alone, which covers both."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed-differently
    reason: "Passing another decision to handBackStop changes only the settle record's outcome: the report's rules come from the driver's rule list, which already held the re-step rule. The hand-back rule now also replaces that entry."
---

# Fixer report, code round 1

## Changes

- **F1:** added `TransientClass.DriverBounded` and `LoopSpec.LeavesToDriver`; loom arms it from the run's seeded driver and batten always.
  Updated the descriptions of the loop's re-step, the friction reflection stencil among them, and the change description.
- **F2, F7:** limited the halt cause to verdict stops in `lymClassOf`; added the network-at-blocked and look-alike rows.
  The tackler rule text for a leftover transient error no longer says it outlived a re-step.
- **F3, F6:** `pushOwnerCommit` takes a claim flag and wraps `ErrClaimPushRefused` only for a not-fast-forward rejection and a deferred push.
  Added claim rows for the transport failure, the deferred push and a moved-ref rejection.
- **F4:** added `TestFixerSpawnFailureIsAForkError`.
  It exposed a source defect: the cold verify-gate fixer's start goes through a seam that marks the error `agent-start`,
  and `shedtransient.Class` let that mark win, so the kind never read as `fixer-fork`.
  `Class` now matches `ErrFixerFork` first and `Mark` re-marks to match; `TestClassAndMark` has the marked row.
- **F5, F11:** the change description's door is `one-way` and its blast radius `shed`, with the format change named.
- **F8:** added `TestGoDriver_FailedBoardSyncHandsBackWithNoRestep`.
- **F9:** `BoardSync` is a required seam in the batten wiring test, which also checks batten's loop arming.
- **F10:** the failed-gate rows assert `StuckGateAttempts`.
- **F12:** the status spec lists `stuck_cause` and its fold rule.
- **F13:** a failed board sync quotes its own hand-back rule.

## Self-check

- fix-proposal, MEDIUM, the F13 change did not alter what the stop report quotes: fix with own change (the driver's last rule is replaced, and the F8 test asserts it).
- fix-proposal, LOW, a push deferred over a dirty replay path is also wrapped as a claim refusal: deferred (below).
- fix-code-correctness, LOW, a bounded-class error at a blocked run got no retry from either side: fixed as proposed (the error stop reads its transient class; one row added).
- fix-consistency, LOW, `AnomalyTransientStop`'s doc comment still described the old re-step: fixed as proposed.
- fix-consistency, LOW, stale sentences in `internal/sheddriver/doc.go` and the tackler rule text: fixed as proposed.
- fix-affected-set, LOW, the `AnomalyTransientStop` twin: duplicate of the fix-consistency finding, fixed as proposed.

## Gate

`lym gate test` ran tier 0 and tier 1 over the changed packages.
Tier 1 passed. Tier 0 had one failure, the F4 defect above; the tier 0 re-runs after that fix and after the self-check fixes passed.
The self-check edits to `internal/boardengine` were a comment only, and tier 1 was not run again.

A later comment-line check found three over-long comment lines this round added,
in `internal/loomcli/looparm_test.go`, `internal/shedtransient/shedtransient.go` and `internal/shedverbs/loop_test.go`.
Each is rewritten as shorter lines, with no code change, and tier 0 was run again over those three packages and passed.

## Disputed

None.

## Deferred

- **Self-check, dirty-path deferral (part of F6):** `PushRecorded` returns nil both for a held board lock and for an uncommitted change on a replayed path,
  so `pushOwnerCommit` cannot tell them apart, and a claim deferred over a dirty path is still classed as refused.
  The cost is one board sync and re-step before the hand-back.
  Telling them apart needs `fabricengine` to report why a Bolt push was deferred, a change to the contract of every Bolt push.
  A check for any uncommitted file in `boardengine` would instead unclass a real lock deferral whenever an unrelated file is dirty.
  The `ErrClaimPushRefused` comment now says a push that stayed deferred is wrapped.

## Rulings

None.
