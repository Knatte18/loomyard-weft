---
verdict: BLOCKING
findings:
  - id: F21
    severity: BLOCKING
    class: design
    location: _lym/plan/07-finalize-queue-entry.md:104
    summary: "`PATTERN-test-stand-ins`: card 7 adds a hand-written resolver fake and a `tier0` test, this round's backstop row included, that fakes fabric, tip and push-ledger behaviour; its `queueHub` reuses `newFinalizeAt`'s stand-in reads; card 9's `WriteLedgerLanding` closure and injected `RecordsToHold` failure stand in for other modules too."
    fix: "In card 7, delete the Create lines `plan:internal/landingshed#lockReadingResolver` and `plan:internal/landingshed#TestFinalize_QueueEntryAndOutcome`, and add Create `plan:internal/landingshed_test#TestFinalizeQueue_EntryAndOutcome` -> `func TestFinalizeQueue_EntryAndOutcome(t *testing.T)`. Replace the `tier0` sentence and the `lockReadingResolver` sentence with: `TestFinalizeQueue_EntryAndOutcome`, tier1 in `finalize_queue_integration_test.go`, over `queueHub`. Keep the rows that need no agent session there (F22 covers the others). Do not build `queueHub` on `newFinalizeAt`'s deps: that helper returns a built `*Finalize` and keeps `landingshed.NewTestDeps`' literal parent tips, task head and holds-work reads. State that `queueHub` builds each run's Deps with those reads and the ancestry read taken from the real pair (`Fabric.ReadParentTips`, `Fabric.HoldsWork`, `Fabric.HeadSHA`, `Fabric.IsAncestor`, `fabricengine.ParentHoldsTaskWork`), writes ledger landings through `runpusher.RecordLanding` on `runpusher.ParentTarget`, reads them back with `pushledger.Read`, and provokes every failure through state (an unwritable ledger or queue entry through `permkit.Chmod`) with no injected error. The two `PullRequest.Mode` rows rest on a seam only loomcli fills for real: build it from the exported module that reads the setting, or move those rows to a loomcli tier1 test; which exported lookup can serve it is unverified. In card 9, say the test's `WriteLedgerLanding` closure records each call and passes it to `runpusher.RecordLanding`, and that the `RecordsToHold` failure row provokes the failure through an unreadable ledger file that `queueHub`'s closure reads. The `validate-plan --overlay` run with the card 7 target change, combined with F22's card 10 deletion, passes."
  - id: F22
    severity: BLOCKING
    class: decision
    location: _lym/plan/07-finalize-queue-entry.md:112
    summary: "`PATTERN-test-stand-ins`: the planned rows that need an agent session turn have no admissible stand-in (card 7's `conflict`, needed-session and failing-gate fixer rows, card 9's conflicting fast-forward row, card 10's hand-written `finalizingSeats` and fixer rows), and no recorded LLM-session stand-in exists in the repository."
    fix: "Choose one and record it through the parent. (a) Accept the gap: delete card 10's Create `plan:internal/landingshed_test#finalizingSeats`, its sentence and its fixer-running row, drop the session-turn assertions of cards 7, 9 and 10, and record with an `Added after Discussion` entry that D7's running-fixer criterion and D8's unlocked conflict session are held by code review; or the operator allows those rows to use the package's standing session fakes (`shedfake.MergeShuttle` and a `FixerSeats` fake) as a stated exception. (b) Build what is missing first: a recorded LLM-session stand-in below `shuttleengine`, with its contract test, and drive the real resolver and `seatengine` over it. `docs/research/no-fake-other-modules.md` says that stand-in does not exist yet. The `validate-plan --overlay` run with the card 10 deletion, combined with F21's card 7 change, passes."
prior:
  - id: F16
    status: resolved
  - id: F17
    status: resolved
  - id: F18
    status: resolved
  - id: F19
    status: resolved
  - id: F20
    status: resolved
---

### [BLOCKING] The new tests stand in for other repository modules

**Location:** `_lym/plan/07-finalize-queue-entry.md:104`

**Issue:** `PATTERN-test-stand-ins` bars a type or seam function written by hand in place of what another module fills
in production, and says no change adds one.
Card 7 creates `lockReadingResolver`, which answers resolved in place of `mergeresolve`.
Its `tier0` test adds `MergesClean` and backstop seams and injects another module's errors
over `finalizeGateFixture`'s fakes.
The row added this round, a backstop that sets `landed` during the tip read, rests on faked ancestry,
parent tips and a faked ledger write.
`docs/research/no-fake-other-modules/loom-landing.md` lists these fixtures' kinds under `landingshed` as ones to replace
with the real module.
`queueHub` is described as built over `newFinalizeAt`'s deps,
which come from `NewTestDeps` and carry hand-written tip, head and holds-work reads.
Card 9's ledger closure is described as recording calls, with no real writer behind it.

The incremental rule would limit a new finding to changed text,
and the constraints rule requires every PATTERN violation to be recorded; the constraint wins.

### [BLOCKING] Rows that need an agent session cannot be written as planned

**Location:** `_lym/plan/07-finalize-queue-entry.md:112`

**Issue:** A conflict session and a fixer turn are LLM sessions.
The pattern admits a stand-in for one only below the module that reaches it, answering from recordings.
None exists, so every route to these rows is either a fake of a repository module or a missing piece.
The decision record's D7 and D8 acceptance criteria ask for some of these rows at tier 1.

## Focus entries

- Entry 1, arming a detached worktree: not a defect.
  The calls ahead of `Shed.Step` and `Shed.Run` that read the current branch go through `landingBranches`,
  which card 8 changes, and card 8's `wireLanding` rows drive it with and without a marker.
- Entry 2, a refused restore: not a defect.
  `step` and `run` return a blocked result with the way forward last in its reason,
  and `sheddriver`'s `preconditionUnmet` rule hands it back.
- Entry 3, a `landed` run: no route found that merges, resolves, clears the outcome or lands again.
- Entry 4, the marker path: not a defect.
  The anchor's `.lym` is excluded by `excludePatternFor`, and writers and readers resolve the same anchor.
- Entry 5, import cycles: not a defect.
  `fabriccli` gains only `runpusher` and the new `landingqueue`,
  and the one in-package `runpusher` test that imports `hubforge` is the file card 11 changes.

## Observed outside this round's finding rule

This is not a finding, since it sits on text this round did not change.
It was read in the code and not run.

- `_lym/plan/05-finalize-lock-free-merge.md`: removing the lost-race condition makes every `Finalize` run the lock-free
  merge.
  `newFinalizeAt` in `internal/landingshed/finalize_integration_test.go` leaves `FinalizeLostRaces` zero,
  so it runs none today.
  After card 5, `parentMergeTip` returns `NewTestDeps`' literal upstream `parent-tip`, which no repository holds,
  so `TestFinalize_OverRealHub` should fail.
  The card targets neither that file nor the other tests that rely on the zero value,
  and its ImpactSummary says the change stays within the unlocked-pass tests.
