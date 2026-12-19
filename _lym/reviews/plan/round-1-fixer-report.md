---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Card 1 takes the narrowing option, but the orch resend is no answer of the function: it fires in the same call after postStall sets PostedAt (knockoff.go, chaseStall), so an answer computed ahead of the effects would miss it. The resend keeps its condition in the method, OrchSentAt is no input, and the function calls piecerTakesStall itself instead of taking it as a parameter."
  - id: F2
    disposition: fixed-differently
    reason: "judgeOverrun takes no bound, and it also loses the waitUnread and waiting parameters: the declared-wait branch gates the idle stall too, and splitting its keep would reorder the kept stalls, so it stays in the method. The chased flag stays an input, computed by the method from the recorded stalls."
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
    disposition: fixed-differently
    reason: "Both cases are added. Card 17 names only the three refusal rows of TestRunCmd_ResumeDispositions as covered, since the test's handed-over and clean catch_up rows (run_test.go) are held by neither case."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "Step 1 keeps a ten-minute re-exec wait and asserts Run returns within a minute. The proposed one-minute wait would not fail against the harness context, since lock.AcquireWriteLockWithin (loop.go, daemon.run) takes no context."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed-differently
    reason: "Step 6 asserts two ticks in all for the burst, not one: the existing subtest at loop_test.go:262 asserts the start's tick and the burst's."
  - id: F13
    disposition: fixed
  - id: F14
    disposition: ruling
    reason: "Parent decision under Added after Discussion: card 17 moves each sole-holder wired tier0 test's case into TestBattenCLI_ActsOnEachMovedRule or a table row, then deletes the test."
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
---

## Changes

All changes are to plan cards under `_lym/plan`. No code or test changed, so nothing was red-checked. `lym loom validate-plan` answers ok with informational findings only.

- F1: `01-dobby-chase-rules.md`: `nextChaseMove` answers only what precedes every effect; the effects stay in `chaseStall` in today's order.
- F2: `02-dobby-stall-rules.md`: `judgeOverrun` takes no bound, the `settlingLive` and `DriverAlive` reads stay conditional, `runStallFacts` lists its fields, and the declared-wait rows left the table.
- F3: `03-dobby-start-rules.md`, `08-dobby-pass-flows.md`: `firstPassOutcome` answers from side-effect-free facts; the fallthroughs are steps of the pass flow.
- F4: cards 3 and 8: `fastLaneOrder` takes the worktree name and no going set; the run-going case is a pass-flow step.
- F5: `18-shed-innerrun-rules.md`: `binaryRestepAction` holds only the terminal choice.
- F6: cards 4, 5, 12, 13 and 18 state that each fact is read only where it is read today, and name the sites. Card 13 also keeps the quoted error texts of its two reason rules.
- F7, F8, F17: `14-batten-tier0-rig-wiring.md`: the added wiring cases, the deletion list by subtest, `wiring_test.go`, the `After` cards and `writeBoardHub` under `Move`.
- F9: cards 13 and 18 edit `cmd/lym#fileLengthRatchet`; `00-overview.md` names the shared file.
- F10, F11, F12: `09-dobby-loop-daily-flows.md`: steps 1, 2 and 6, the hold guard and the subtest list.
- F13: cards 9, 10, 14, 16, 17 and 22 search `pattern/` and the package's `.go` files for deleted test names.
- F15: `07-dobby-rig.md`: the further types and constructors under `Move`. The fakes that the unwritten flows of cards 8 and 9 use beyond these are unverified.
- F16: card 13: the pause-cover sentence, no `statusFound` input to `windowReopens`, and the reconcile placed in `battenPreRun`.
- F18: card 3: the backoff reset condition and its row.

## Self-check

- fix-consistency, MEDIUM, overview says the packages share no test file: fixed.
- fix-consistency, MEDIUM, `writeBoardHub` missing from card 14's `Move`: fixed.
- fix-consistency, LOW, the wiring test's opening sentence does not fit the added cases: fixed.
- fix-claims, MEDIUM, card 17 claims every `catch_up_` row is covered: fixed differently, naming the three covered rows.
- fix-claims, MEDIUM, card 18 carries a spent-cap case that test lacks: fixed.
- fix-claims, LOW, wrong `arm.go` line cite: fixed.
- fix-claims, LOW, `writeBoardHub` not under `Move`: fixed, with the consistency line above.
- fix-proposal, LOW, `writeBoardHub` not under `Move`: fixed, with the same change.
- fix-proposal, LOW, step 6 cannot run over one harness: fixed.
- fix-affected-set, MEDIUM, three `TestBattenPreStep_RefusalKinds` rows without a wiring case: fixed.
- fix-affected-set, MEDIUM, continue-pass and resume-parked effects unnamed: fixed.
- fix-affected-set, LOW, the `--no-reopen` case unnamed: fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings

- F14 asked for a parent ruling on a wired `tier0` test that alone holds a rule. The ruling is that card 17 moves its case into the wiring test or a table row and deletes the test. Changed: `17-batten-cut.md` step 3 and its file list, which now includes `wiring_test.go`. Nothing was left undone, and no message to the parent was needed.
