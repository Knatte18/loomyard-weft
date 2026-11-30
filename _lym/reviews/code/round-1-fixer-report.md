---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The parked check runs before the battenAlive branch and counts only a registered batten process, as proposed. The proposal's \"a live driver strand alone still passes\" was not made: a resumed LLM driver is only a strand with no park marker (internal/pairteardown/teardown.go probeQuiet), and a parked one writes the marker (contracts/stencils/shed/shed-template-driver.md:146-149), so a strand without it refuses. The integration test holds no driver lock at all, so its first refusal rests on the uncommitted mark alone."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "A parked run is also refused on a live unparked driver strand, so the row ParkedRunWithALiveDriverStrandWaitsThenEnds was not kept: it is now ParkedRunWithAnUnparkedDriverStrandRefuses. The held-driver-lock row was added, and a live-loop row. The proposed strand-passes behaviour would let a hand reed down end a resumed LLM driver between its steps."
  - id: F4
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
---

# Fixer report, code round 1

All tiers (0, 1, 2) of `internal/pairteardown`, `internal/dobbyengine`, `internal/battencli`, `internal/loomcli` and `internal/reedcli` passed after the last behaviour change.
The gate then rejected comment lines this round added, as wrapped at a fixed column or at least 120 characters long.
Commit `a64db2a83` breaks them at sentence boundaries in `dobbyruns_integration_test.go`, `pairteardown/doc.go`, `parkmark.go` and `skip.go`.
It changes comments only, and all tiers of `internal/pairteardown` and `internal/battencli` pass on the final tree.

## Check this: one commit holds broken code

Commit `cd1d63b4f` includes the deliberate red-check break in `internal/pairteardown/skip.go`: my restore edit did not match, and I committed in the same step.
Commit `173dbd603` removes it, and the tiers above ran after that.
History was not rewritten.

## Changes

- F1, F3, F8: `settledForSessionDown` reads the parked check before `battenAlive`.
  A parked run is refused for a registered batten process, a held Go-driver lock, a live loop or an unparked driver strand.
  The integration test runs under a running batten record and a live dobby record. Docs updated in `skip.go`, `pairteardown/doc.go`, `reedcli/doc.go`.
- F2: the two `logger.Warn` calls became `parkCapNotices` episodes, ended when the notice goes out or is no longer owed.
- F4: the close guard uses `resuming`, which includes the child driver lock.
- F6: `TestDobbyRuns_ReadsWhatAParkedRunsSlotRestsOn`.
- F7: new rows in `TestParkedRuns` and `AParkedRunIsNeverChased` in `TestSevereHalts_StallChase`.
- F10: the `lym reed down` help names the parked case.
- F11: `ResumePass` is called first; only a spawned resume counts toward the cap.
- F12: `judgedParked` (`pairteardown/parkmark.go`) reads the whole run only when a mark is committed.
  A worktree with no records checkout, or a record that does not decode, reads as unparked, the latter with a warning as before.
- F13: the `NoSlot`, `startReady`, `slotsTaken` and package docs agree.
- F14: blast radius is `runs`. The change description was also brought in line with F1, F3, F4 and F7, and `lym loom validate-description` passes.

Loosened checks are recorded as trailers in `bc1d5c8cf`.

### Red checks

- `TestParkedRuns`, with the guarded code broken:
  - driver-lock row: closed `p` with the child driver lock held;
  - in-flight and cancel row: closed `c` and `p`;
  - unparked-memory row: the memory stayed `Closed`;
  - not-resumed row: resumed `away` and `free`;
  - spawn-failure row: `Resumes` was 1;
  - cap-notice row: `CapNoticed` was set after the failed post.
- `AParkedRunIsNeverChased`: a chase went to the orch.
- `TestEndBeforeSessionDown`, under the old order: `ParkedRunReadAliveOnlyBetweenPasses` was refused, and the registered-batten, held-lock and live-loop rows failed.
- `ParkedRunWithAnUnparkedDriverStrandRefuses`: the down went through with the strand check dropped.
- `TestDobbyRuns_ReadsWhatAParkedRunsSlotRestsOn`: `waiting` read no pending dependency and `working` read its child lock held.
- `TestIntegrationParkedReedDown_...`: under the old order, the committed-mark down was refused as running.
- Not red-checked: the changed call list of `FinalizeDoneWithALiveBattenRefuses`.
- No test covers the end of a `parkCapNotices` episode (log level only) or the two unparked fallbacks of `judgedParked`.

## Self-check

- fix-consistency, LOW, `resumeParkedRuns` doc's stranded "So": fixed.
- fix-consistency, LOW, package doc lacks the failed-spawn rule: fixed.
- fix-consistency, LOW, `slotsTaken` doc: fixed.
- fix-consistency, LOW, `parkmark.go` header: fixed.
- fix-code-correctness, LOW, cap-notice episode outlives its park: fixed.
- fix-affected-set, LOW, slot rule's `NoSlot` definition: fixed.
- fix-proposal, MEDIUM, a resumed LLM driver can be ended: fixed.
  That a driver stopping at a wait row writes its park marker rests on the driver stencil's rule; no test drives it.
  The dobby's close of a parked LLM run depends on it: without the marker the close is refused and retried.
- fix-proposal, LOW, cap-notice episode: fixed, same change as the code-correctness finding.

## Disputed

None.

## Deferred

None.

## Rulings

None.
