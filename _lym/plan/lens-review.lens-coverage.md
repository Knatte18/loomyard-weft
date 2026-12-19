```yaml
lens: coverage
outcome: reported
```

Coverage lens: I checked every decision and acceptance criterion of the decision record against the plan's cards and their planned tests. I found eight defects.

**1. MEDIUM — D2 and the D2 acceptance criterion: several families D2 lists as moving get no pure function.**
- **Premise.** D2 names these families as "families that move", and its criterion requires each to end "as an unexported pure function called by the code that held it":
  - `internal/driftengine`: the resolution of a configured relative directory.
  - `internal/orchcli`: the start refusal over the worktree's geometry, the launch arguments, the parent orch strand choice, the halt's autonomy carry and the runs window title.
  - `internal/beamcli`: the root-hold reading of a beam with no owner.
- **What the plan does.** It declines each one as already pure or as a lower package's answer, with no function moved:
  - the overview's "Reading of D2" bullet;
  - card 3 (`03-drift-step-rules.md`, the step-dir bullet);
  - card 23, the "other families" bullet;
  - card 28, the root-hold bullet.
- **The D2 rule it stretches.** D2's already-pure clause names only `driftengine`'s diff, expectation, verdict and `metaDirFor` rules, and `farmserve`'s trim choice. It does not name these.
- **Why it needs the parent.** The carry-over finding `d2-lists-families-its-criterion-excludes` is still open and licenses nothing. This is a decision for the parent to record (class `decision`), not one the plan can settle on its own reading.
- **Fix.** Either move each family as D2 states, or ask the parent to record the narrowing.

**2. MEDIUM — the redundancy-report deletion decisions: tests are deleted before any report run, so the before-cut proof cannot cover them.**
- **The record's rule.** The arbiter's entry, point 4, says the proof that no deleted test held a rule alone is "the before-cut report, which names each candidate's covering tests". The parent's entry asks for one deletion card per package, never one card per test.
- **What the plan does.** Flow and fold cards delete tests before their package's cut card runs the report:
  - card 4 deletes `TestDriftVerify_ParentAgreementCarriedWhileAsking` and `TestDriftVerify_RunAgentCapsTheParentAskByTheRunsStart`;
  - card 6 deletes `TestCaptureCurrent` and `TestFailedCaptureError`;
  - card 14 deletes `listenersocket_integration_linux_test.go`;
  - card 18 deletes eleven trigger tests;
  - card 25 deletes four tests;
  - cards 30 to 33 delete the four refusal files, five tick tests, `dobbynoticestamp_integration_test.go`, six deps tests and `ownerarchive_integration_test.go`.
- **Why that breaks the proof.** The cut cards run the report only after those cards (`07-drift-cut.md` step 1, `21-orch-cut.md` step 1, `26-orchcli-cut.md` step 1, `34-beam-cut.md` step 1). Those runs have no row for the tests already gone. Only card 1 runs its report before it deletes anything.
- **Fix.** Run each package's report before its first deleting card, for example in its rig card. Alternatively, keep every deletion in the cut card.

**3. MEDIUM — D4 and D5: a branch that deletes data loses its test.**
- **What card 6 deletes.** `06-drift-capture-compare-flows.md` keeps one backup row and says "the backup subtests go, their cases now rows of `TestCheckDirs` and `TestStepRules`".
- **What `TestStepRules` cannot hold.** Card 3 gives it only `backupNumber` rows and `missingDirRefusal` rows. Two branches of `internal/driftengine#backUpBaseline` (`capture.go:223-258`) stay outside it:
  - `TestRunCapture`'s "a meta dir beside an empty baseline is cleared…" (`capture_test.go:621`), which reaches `os.RemoveAll(metaDirFor(baselineDir))`;
  - the rollback when the metadata move fails.
- **Why it matters.** Both branches delete or move records, so under test economy each is critical and keeps a row.
- **Fix.** Keep a `TestRunCapture` row for the empty-baseline metadata clear.

**4. MEDIUM — D5 Kept and the D5 criterion: card 15 may drop the check `pattern/PATTERN-peer-join.md` credits.**
- **The cited clause.** `pattern/PATTERN-peer-join.md:47-49` says a key reaches sshd "for the farm user alone" and is "Held by `TestAPeersLoginIsHeldToItsForcedCommandAndPorts`".
- **What card 15 does.** `15-farm-cited-tests.md` lets the step "the approved key as another account" merge or go. That step is the test's assertion of that clause.
- **Why it is not covered by D4.** D4 lists only the `pattern/PATTERN-gate-farm.md` clauses. D5 keeps a cited test's checks.
- **Fix.** Keep the another-account refusal as a case.

**5. LOW — D2 "rows join that test": two new tables duplicate rules that existing `tier0` tests already cover.**
- **Card 9 and `TestUpdateChoice`.** `09-farm-update-rules.md` says "No test of the package tests these choices". Yet these tests are `tier0` (`update_test.go`, opening with `tiercheck.Require(t, 0)`) and test the drain, pending and retry-span choices:
  - `TestBeginRefusesWhileTheFarmDrains`;
  - `TestASecondCallerAskingForAnUpdateWhileOneIsPendingIsRefusedAndClosedOnceItEnds`;
  - `TestACallerWhoseUpdateTheFarmCannotReceiveIsClosedWhenTheRetrySpanPasses`.
- **Card 23 and `remoteControlStrand`.** `23-orchcli-rules.md` adds a new table, but the `tier0` test `internal/orchcli#TestStart_LaunchPassesAndMarksRemoteControl` already tests the rule.
- **Why it matters.** The overview's "Reading of D2" counts only tests at a higher tier, a narrower test than D2 sets. D2 makes a moved rule's table a new top-level test only where no test of the package already tests that rule.
- **Fix.** Add the rows to those tests instead of creating new top-level tests.

**6. LOW — D4 and D5 for `internal/orchcli`: a case of a deleted test is never placed.**
- **What card 25 drops.** It deletes `internal/orchcli#TestOrchIntegration_Refusals` and moves only its `BeamUp` geometry cases into `TestOrchInBeam`.
- **What it leaves out.** The test also holds a permission-mode step (exploration of `refusal_integration_test.go`). No card names a row or flow for it, and none records it as deleted.
- **Fix.** Name the row or flow that takes the permission-mode step, or record why it goes.

**7. LOW — the D7 review criterion: two `internal/orchengine` statements conflict.**
- **What the record asks.** The criterion wants `internal/orchengine` "stated as having no `tier1` cost".
- **What the plan says.** The overview's D7 bullet says the change description "states that row as measured", 0 git calls and 0 processes.
- **What card 34 omits.** Step 7 covers only `lymnet/farmserve`'s missing row.
- **Fix.** Have card 34 state `internal/orchengine` as holding no `tier1` test, with its row reading zero.

**8. LOW — the D2 review criterion: card 3 changes how backup numbering behaves.**
- **The change.** `03-drift-step-rules.md` replaces the per-candidate `os.Lstat` probes of `internal/driftengine#nextFreeBackup` (`capture.go:262-276`) with one `os.ReadDir` of the parent directory.
- **The criterion it breaks.** "No change of behaviour", where the diff "only extracts the decision and calls it".
- **Where behaviour differs.** Before, a permission error made every candidate count as existing. After, the card's own text says an unreadable parent gives `.1`. A name that only `Lstat` resolves can also be read differently.
- **No test holds the new branch.** None of the planned tests holds the unreadable-parent case.

**Further tool calls**
- Read `pattern/PATTERN-gate-farm.md:28-40`, `pattern/PATTERN-lym-release.md:30-48` and `pattern/PATTERN-peer-join.md:45-52`: I needed each cited clause's exact text to judge cards 15 and 16, and my context held only the citation line numbers.
- Grepped `serve_test.go`'s imports and `lymnet/testkit` for a `farmserve` import: I wanted to know whether card 8's package-clause switch would create an import cycle, which my context did not settle. No `testkit` package imports `farmserve`, so there is no cycle finding.
