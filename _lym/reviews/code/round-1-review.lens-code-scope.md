```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points and the record's added entries (code-scope lens).

**Decisions**

The answer key is the decision record alone, so these are the board entry's `## Goal` points plus the record's `Added after Discussion` entries.

- **G1.** A typed landing-halt kind, set at every halt `landingshed.HandsBack` admits, one per cause. Built by C1, C2 and C3.
- **G2.** The kind is persisted beside the run's status, so a restarted driver reads it. Built by C4.
- **G3.** The two transient kinds: budget-only and memory pressure. Built by C1.
- **G4.** The driver's landing hand-back rule asks the `landing-rerun` row and re-runs once per Finalize visit, kept across a driver restart. Built by C5, C6 and C7.
- **G5.** The re-run is a `lym-settle` event whose actor is lym. Built by C8.
- **G6.** The D4 and D5 acceptance criterion stands as amended, plus the doc.go wording criterion.
  - The D5 cases are built by C11 (`TestGoDriver_LandingRerun`), and the doc criterion by C10.
  - The D4 cases are built by no change in this range. They belong to commit `3229d5a47` (the extra review round), which is below the merge base. This task takes D5 whole, not D4, so this is no scope gap.
- **G7.** Exports: the kind type in landingshed and its field on `shedengine.Status`. Built by C1 and C4.
- **Added entries.**
  - "D5 stands as written", "D5 and D6 stand in place of rules 3 and 4" and "the parent's directions frame the design" are built by C1–C8.
  - "D3 stands; every call names its actor" applies through C8: the re-run's event names `lym` as actor, with the stop and the rule as its what.
  - The entries on D1 (piecer), D4 (piecer, then arbiter), knock-off, D6, D7, D8 (both digest entries), D9's triage agent and the note flag belong to other tasks. This diff builds none of them, and no change touches them, which is correct.

**Changes**

- **C1.** `HaltKind` type, its constants, `Transient` and `TransientHalt` (`internal/landingshed/handback.go`) → G1, G3, G7.
  - The nine kinds beyond the eleven D5 lists (`attempt-record`, `lock-unreadable`, `fixer-over-caps`, `fix-review-changed`, `parent-push-refused`, `github`, `task-push`, `pull-request`, `parent-not-pulled`) trace to G1's "every halt HandsBack admits". Each one marks a `LandingStopPrefix` halt at Parent-Align or Finalize.
- **C2.** The `landingHalt` helper, `gateHaltKind`, `fixerOutcome.haltKind` and `haltRow`, the extra return of `parentGuard.stillHeld`, and the kind at every landing halt site (`finalize.go`, `finalize_batch.go`, `finalize_pr.go`, `parentalign.go`, `fixerrun.go`, `verifygate.go`, `stuck.go`) → G1.
- **C3.** The added `""` arguments to `pushTask` and `githubFailure` in `prreview.go` → forced by C2's signature change.
- **C4.** `OutputPointer.HaltKind`, `Status.HaltKind` (`halt_kind`), `persistHalt`, the `haltKind` parameter of `persistMarked`, the clears in Goto, Relaunch and `WriteFailedStop`, and the `shedengine/doc.go` paragraph → G2, G7.
- **C5.** `shedrun.SettleLandingRerun` → G4: the re-run recorded in the run's records.
- **C6.** In sheddriver: `Deps.TransientLandingHalt`, `landingrerun.go`, the new rule-table row and action, the `settleStop` case, `facts.LandingRerun` and the `sheddriver/doc.go` rule lines → G4.
- **C7.** Wiring of `TransientLandingHalt` in `loomcli/drivewiring.go` and `battencli/drive.go` → forced by C6, since without it the rule never fires.
- **C8.** `hubevents.ActorLym` and the `SettlementEventDraft` case in `loomengine/arbiter.go` → G5.
- **C9.** `appendToFile` moved from `drive.go` to `reportfiles.go`, and the ratchet entry lowered from 1214 to 1208 → forced by `PATTERN-file-length`. C6 adds 7 lines to `drive.go`, so without the move the file would grow past its ratchet entry.
- **C10.** The `landingshed/doc.go` paragraphs (budget-only re-run at `full`, `HaltKind`, `TransientHalt`), the `parentalign.go` doc line and the `parentguard.go` doc line → the doc.go acceptance criterion under G6, and docs forced by C1 and C2.
- **C11.** Tests: `TestGateHaltKind`, `TestGoDriver_LandingRerun`, the `requireHalt` and `requireEscalateHalt` assertions, the new `arbiter_test.go` rows and the `stopidentity_test.go` seam field → G6's criterion, and forced by C2, C6 and C8.

**Findings**

1. **LOW, class `scope`.** `internal/sheddriver/landingrerun.go:143` (`landingRerunDue`).
   - **Summary:** the re-run fires at Parent-Align as well as Finalize, but G4 bounds it "once per Finalize visit", and D5 gives the reason as "so the landing gate runs again under the parent lock".
   - **Evidence:**
     - `landingRerunDue` checks only `stop.HandBack`, the blocked state and the kind, never the row.
     - `HandsBack` admits both rows (`internal/landingshed/handback.go:15-18`), and C2 sets transient kinds at Parent-Align (`parentalign.go:204`).
     - Parent-Align's gate runs after `parentMergeTip` has already released the lock (`parentalign.go:244ff`: `defer guard.release`; the gate runs at line 199). So at that row the re-run is not "under the parent lock" as D5 states.
     - The change description's "Design decisions" names the extension as the writer's own choice (`_lym/landing/summary.md`, "The re-run applies to both landing rows").
     - Mitigation: the rule reads only the kind, and D5 says the hand-back rule asks the row before it hands back, without naming the row. So a reading that licenses both rows exists.
   - **Fix:** limit the re-run to the Finalize row, for example by handing the producer to the told `TransientLandingHalt` check so landingshed answers false for Parent-Align. Otherwise the parent rules the Parent-Align extension in.

No other change lacks a trace, and no goal point this task takes is left unbuilt.

Tool calls:
1. Grepped sheddriver, shedadapters and loomengine tests for hard-cap grant tests, and ran `git log --stat` on `3229d5a47`, to see where the criterion's D4 cases live. My context held no file outside the review range for them.

I created no throwaway repositories.
