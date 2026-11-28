---
dispositions:
  - id: F21
    disposition: fixed-differently
    reason: "The premise holds. The proposed rebuild of queueHub in package landingshed_test from Fabric reads, runpusher.RecordLanding and hubgeom/dobbyengine lookups would itself hand-write loomcli's unexported fills: LandLocally (landingdeps.go:927, recordHeldLanding keeps a held records commit, which runpusher.RecordLanding at parent.go:719 replaces), RecordsToHold (oldestHeldRecords, landingdeps.go:993, with ancestry and upstream checks), and the UpstreamLacks rules of the Backstop seams. PATTERN-test-stand-ins says a test that cannot drive the real module belongs in that module, so the queue tests move to internal/loomcli and build each run's Finalize over landingDeps, as parentFixture.finalize does at landlocally_integration_test.go:62."
  - id: F22
    disposition: ruling
    reason: "Parent ruling (Added after Discussion, 2026-11-28): the session-turn rows use shedfake.MergeShuttle and a FixerSeats fake as a stated exception to PATTERN-test-stand-ins, named in each test's description. Carried out in cards 7, 9 and 10."
---

# Round 3 fixer report

## Changes

- **F21, fixed differently.** The proposed change was not made as written.
  The reviewer proposed hand-built Fabric, ledger and setting-lookup reads in `package landingshed_test`.
  Those reads would copy unexported `internal/loomcli` code: `landLocally`'s held-records logic, `oldestHeldRecords` and the `UpstreamLacks` rules.
  The fix moves the queue tests into `internal/loomcli` instead, where every production fill can run.
  - Card 7:
    - Dropped the Create lines `plan:internal/landingshed#lockReadingResolver` and `plan:internal/landingshed#TestFinalize_QueueEntryAndOutcome`.
    - Moved `finalize_queue_integration_test.go`, `queueHub` and `newQueueHub` to `internal/loomcli`.
    - Added Create `plan:internal/loomcli#TestFinalizeQueue_EntryAndOutcome` and `plan:internal/loomcli#spentFixerSeats`.
    - Replaced the `Uses` lines for `finalizeGateFixture`, `recordingParentMerger`, `newTestDeps` and `newFinalizeAt` with `parentFixture`, `newParentFixture`, `pushledger#Read`, `configengine#Set`, `permkit#Chmod`, `shedfake#MergeShuttle` and `prkit#`.
    - Rewrote the Tests section:
      - `queueHub` builds each run over `landingDeps`, replacing only the gate command and the two session seams.
      - A row that asserts a seam's commits wraps the production fill in a recording closure.
      - Every failure comes from state, through `permkit.Chmod` or a queue directory that is a file.
      - The former tier0 rows are now `TestFinalizeQueue_EntryAndOutcome` rows.
      - The `trail` row lands through its pull request on `prkit`'s fake.
      - The section states why the tests sit in `internal/loomcli`.
    - Both `PullRequest.Mode` rows now run on `landingDeps`' own `pullRequestModeSeam`. That settles the review's unverified lookup.
  - Card 8: `TestFinalizeQueue_ResumedDetached` and its `queueHub` and `newQueueHub` Uses move to `internal/loomcli`. The reason line no longer says `queueHub` cannot build loomcli's shed.
  - Card 9:
    - `TestFinalizeQueue_LandsABatch` and `TestFinalizeQueue_LeavesOutAMember` move to `internal/loomcli`.
    - `MemberDeps`, `WriteLedgerLanding` and `RecordsToHold` are the production fills (`memberLandingDeps`, `writeLedgerLanding`, `oldestHeldRecords`). The leader's `WriteLedgerLanding` is wrapped by a recording closure.
    - The `RecordsToHold` failure row makes the parent's ledger unreadable. The recording closure makes it readable again before it passes its first call on, so the ledger landing can still be written.
    - The `recordingParentMerger.MoveCodeTo` sentence says the method exists only to satisfy the widened interface, and that no new row scripts it.
    - The D6 pusher-criterion reason line now names the test that already drives the ledger hold.
  - Card 10: `TestFinalizeQueue_BisectsAFailedBatch` and `finalizingSeats` move to `internal/loomcli`. `finalizingSeats` wraps `spentFixerSeats`, so one `FixerSeats` fake remains. `internal/loomcli/doc.go` is under Uses, as the validator asked.
- `lym loom validate-plan` answers `ok: true`.

## Self-check

- fix-consistency, MEDIUM, card 9's `RecordsToHold` closure disagrees with the seam's "or records" contract: fixed differently. The closure is gone, and the seam is the production `oldestHeldRecords`.
- fix-consistency, LOW, card 9's stale D6 pusher-criterion reason: fixed.
- fix-consistency, LOW, two `FixerSeats` fakes with no stated relation: fixed. `finalizingSeats` wraps `spentFixerSeats`.
- fix-claims, MEDIUM, `RecordsToHold` closure copies part of `oldestHeldRecords`: fixed by the move to the production fill. This is a duplicate of the consistency finding.
- fix-claims, LOW, `LandLocally` through `runpusher.RecordLanding` has no records commit: fixed by the move. `LandLocally` is the production `landLocally`.
- fix-proposal, MEDIUM, the test `LandLocally` replaces a held landing that production keeps: fixed by the move to `landingDeps`.
- fix-proposal, MEDIUM, `RecordsToHold` re-implements `oldestHeldRecords`: fixed by the move. This is a duplicate.
- fix-proposal, MEDIUM, the `MergesClean` and `Backstop` fills cannot be called from `landingshed_test`: fixed. The tests move to `internal/loomcli`, as the pattern's "the test belongs in that module" asks.
- fix-proposal, LOW, `runpusher.RecordLanding` restarts a real pusher in tests: fixed by the move. `queueHub` runs on `parentFixture`, whose landing tests already run the production `landLocally` and its pusher restart.
- fix-proposal, LOW, unreadable setting file, and the `trail` row's GitHub calls: fixed. The fix-claims lens read that `LookupWithSource` returns a file's read error. The `trail` row now lands through `prkit`'s fake.
- fix-affected-set, LOW, `recordingParentMerger.MoveCodeTo` adds a scripted method: fixed. Card 9 states the method exists only to satisfy the widened interface, and no new row scripts it.

## Disputed

None.

## Deferred

- The decision record's acceptance criteria give the D1, D3 and D5–D8 queue criteria as "Tier 1, `internal/landingshed`". The F21 fix plans those tests in `internal/loomcli`, and card 7 states why.
  The record (`_lym/discussion/decision-record.md`) is outside this round's write surface, so its package names are left for the parent to update.

## Rulings

- **F22**: the parent ruling says the session-turn rows use `shedfake.MergeShuttle` and a `FixerSeats` fake, as a stated exception to `PATTERN-test-stand-ins` that each test's description names.
  - Card 7 runs the conflict, needed-session and failing-gate fixer rows on a `shedfake.MergeShuttle` in `Deps.Shuttle`, whose `DuringRun` reads the parent lock record, and on `spentFixerSeats` in `Deps.FixerSeats`.
  - Card 9 runs the conflicting fast-forward row on that `MergeShuttle`.
  - Card 10 runs `finalizingSeats`, wrapping `spentFixerSeats`, and the culprit leader's fixer rows on them.
  - Every one of these tests' descriptions names the exception.
  - Nothing was left undone, and the parent was not told, since the ruling was neither mistaken nor redundant.
