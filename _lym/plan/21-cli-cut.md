# Card 21 — cli-cut

**Edit:**
- `internal/webstercli#`
- `docs/research/no-fake-other-modules/webster-shed.md`
- `docs/research/no-fake-other-modules.md`
- `docs/research/README.md`
- `pattern/PATTERN-run-fsm.md`
- `pattern/PATTERN-tent-exits.md`
- `pattern/PATTERN-tent-git-writes.md`
- `cmd/lym#cwdMutationSubjectFiles`
- `cmd/lym#TestCwdMutation_MigratedFilesStayChdirFree`
- `cmd/lym#pathRules`

**After:**
- `9-cli-reset-rules`
- `10-cli-outcome-rules`
- `15-engine-cut`
- `16-cli-rig`
- `17-cli-bracket-flow`
- `18-cli-reset-flow`
- `19-cli-wiring-flow`
- `20-cli-verify-flow`

**Intent:**
Cut `internal/webstercli`'s narrow tests (D4, D6, D7) from the redundancy report, one card for the package, as the parent's deletion-by-report decision sets.
This card touches the package's `_test.go` files and `doc.go`, production code nothing calls after the cut, per `PATTERN-test-only-code`,
and the docs and guards outside the package that name what it deletes.

1. Run `go run ./cmd/testtiming -redundancy -tags tier0,tier1,tier2 -pkg ./internal/webstercli -out .scratch/test-redundancy-test-cut-webster.md`,
   with tier2 since the package holds its one tier2 test (the parent's per-task redundancy decision).
   Its stderr line `redundancy: internal/webstercli (<n> tests)` and its candidate list are the evidence; the file is not committed.
2. Delete each test whose rule a kept row or flow holds: the rows of cards 9 and 10 or the flows of cards 17 to 20,
   when they assert the same outcome over a case that reaches the same branch.
   Delete each test that re-checks a lower package's rule, pins the wording of a message, refusal, way forward or template beyond what `PATTERN-test-speed` lets a stencil test pin,
   or pins one past finding a row or flow covers (D7).
3. Fold the tier0 cobra and wiring tests of `cli_test.go`, `wiring_test.go` and `refusalnote_test.go` into table tests over the verbs and the wiring modes, one table per behaviour, each case a row (D6).
4. Keep, under their names and with no expected value changed:
   the tier3 smoke tests of `smoke_test.go` and the tier2 tmux test of `cli_tmux_test.go`;
   `TestGateParity_VerifyGate`;
   `TestRecordBatchCmd_Envelope` and `TestRecordBatchCmd_SecretPaths` (D6);
   `TestFixPlanCmd` and `TestFixVerifyCmd`, and recover-batch's spawn and attach tests in `verbs_test.go` such as `TestRecoverBatchCmd_RunningThenTerminal` and `TestRecoverBatchCmd_NeedsFreshEnvelope`,
   as standing fakes on `shuttlefake.Reed` and the hand-written replies (D6 and the added recover-batch entry);
   and each other test on `verbsFakeMasterStarter`, `verbsDiedMaster`, `failingInstructionFiles`, `reedUp` or `openFabric` error closures whose rule no row or flow holds, as a standing fake (D3);
   and `batchpause_test.go`'s `TestBatchVerbs_RefuseUnderAPause`, which holds `refuseCovered`'s real pause-record read and claim of Master, moved onto the rig with its stubbed Master lookup and its expected values unchanged (card 10).
   A case that guards something critical keeps a row or stays asserted by a kept test.
   `reset_test.go`'s `statusFailingGit`, a hand-written `websterengine.Git`, goes with the one subtest it drives, a standalone archive-only start whose uncommitted listing fails:
   the reset is done by then and the listing's failure becomes a warning, a case that guards nothing critical, so no row or flow takes it (D3, test economy).
   A kept tier0 test that reaches real git moves to tier1 or into the wiring flow, so no tier0 test reaches a git read (D3).
   Check it before the commit: run `lym gate test --no-carry --tier 0 ./internal/webstercli` and read the package's tier0 `git_calls` from `lym gate report --slug test-cut-webster`;
   when it is not 0, move the offending test as above and read it again.
5. Delete every hub, scratch-repository and seed fixture builder the rig replaces, `newResetFixture`, `newHostResetFixture`, `newPairFixture`, `newPairFixtureAt` and `seedPersistentPreRunFixture` among them,
   and every helper nothing calls after the cut; the builders the kept tier2, tier3 and standing-fake tests use stay (D4).
6. Rewrite `internal/webstercli/doc.go` to describe the rig, the flows and the core rows the verbs call, naming no deleted fake.
7. Update `docs/research/no-fake-other-modules/webster-shed.md`'s `webstercli` rows for the stand-ins the cut removed, naming what holds the standing ones.
   Extend the preamble `outcome` of `docs/research/no-fake-other-modules.md` and the outcome line of its index entry in `docs/research/README.md`
   with the `webstercli` stand-ins the cut removed, beside the engine's line of `15-engine-cut`, per `PATTERN-research-preamble`; its `status` stays `acted-on`.
   Point each background that names a deleted test at the flow now holding its rule, its PATTERN entry line unchanged:
   `pattern/PATTERN-run-fsm.md` names `TestResetCmd_RecordsTheRunTransitionAtTheNewTip`,
   and `pattern/PATTERN-tent-exits.md` and `pattern/PATTERN-tent-git-writes.md` name `TestResetForTent_MovesOnlyTheOwnBranch`; each then names `TestResetVerbFlow`.
   `cmd/lym#cwdMutationSubjectFiles` and the `//lym:watch` lines of `cmd/lym#TestCwdMutation_MigratedFilesStayChdirFree` gain the CLI's verb-driving files `broadrig_test.go`, `bracketflow_test.go`, `resetflow_test.go` and `wiringflow_test.go`,
   and drop `internal/webstercli/verbs_test.go` if the cut deletes it, so the chdir guard covers the files that now drive the verbs.
   The comment of `cmd/lym#pathRules` that places the subpath-anchored proof in `verbs_test.go`'s PersistentPreRunE case names `TestWiringFlow`'s subpath step in `internal/webstercli/wiringflow_test.go`.
   The search that found these is a repository grep for each deleted test's name and each deleted or emptied file's path outside `internal/webstercli`.
8. Run the report again with the same command as the proof that no deleted test was the only holder of a rule;
   the change description's `webstercli` list names, for each deleted test file, the row or flow step now holding each rule it proved, or why it guards nothing (D7).

The package ends with fewer test lines and fewer top-level tests than its before figures in the overview, counting the tests cards 16 to 20 add.

**ImpactSummary:** Test-only across `internal/webstercli`'s `_test.go` files and its `doc.go`, plus the stand-in inventory's CLI rows, preamble and index entry, three PATTERN backgrounds' test names, one `cmd/lym` guard's subject set and one comment; production changes only by deleting functions nothing calls after the cut.

**Commit:** 21: Cut webstercli's narrow tests to the core rows and the broad flows
