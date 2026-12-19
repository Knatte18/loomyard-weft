# Card 15 — engine-cut

**Edit:**
- `internal/websterengine#`
- `docs/research/no-fake-other-modules/webster-shed.md`
- `docs/research/no-fake-other-modules.md`
- `docs/research/README.md`
- `cmd/lym#fileLengthRatchet`

**Uses:**
- `internal/battencli#TestWire_EverySeamFilled`
- `internal/loomcli#TestWire_BeamRecipe`
- `internal/loomcli#TestWire_DarnRecipe`
- `internal/loomcli#TestWire_EverySeamFilled`
- `internal/loomcli#TestWire_SamplerRecipe`
- `internal/testkit/envkit#TestFullEnv_FillsEverySeam`
- `internal/testkit/envkit#TestNilSeams_ReportsExactPaths`
- `internal/testkit/envkit#TestNilSeams_SkipsNilLegalPaths`

**After:**
- `1-core-leaf`
- `2-reset-rules`
- `3-merge-rules`
- `4-audit-rules`
- `5-verify-gate-rules`
- `6-record-outcome-rules`
- `7-run-level-rules`
- `8-classify-rebaseline-rules`
- `11-engine-rig`
- `12-engine-bracket-flow`
- `13-engine-verify-flow`
- `14-engine-reset-flow`

**Intent:**
Cut `internal/websterengine`'s narrow tests (D3, D4, D7) from the redundancy report, one card for the package, as the parent's deletion-by-report decision sets.
This card touches only the package's `_test.go` files and `doc.go`, and production code nothing calls after the cut, per `PATTERN-test-only-code`.

1. Run `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/websterengine -out .scratch/test-redundancy-test-cut-webster.md`
   (the parent's per-task redundancy decision; the package holds no tier2 test).
   Its stderr line `redundancy: internal/websterengine (<n> tests)` and its candidate list are the evidence; the file is not committed.
2. Delete each test whose rule a kept row or flow holds: the rows of cards 1 to 8 or the flows of cards 12 to 14,
   when they assert the same outcome over a case that reaches the same branch.
   Delete each test that re-checks a lower package's rule (`runplan`, `planindex`, `verifytree`, `gateslot`, `fabriccore`),
   that pins the wording of a message, refusal, way forward or template beyond what `PATTERN-test-speed` lets a stencil test pin,
   or that pins one past finding a row or flow now covers (D7).
   `findingtext_test.go`'s `TestWayForwardSteps` goes by name: card 1's `webstercore` table holds its rule.
3. A test that reaches git or the code index only through `fakeGit`, `fakeIndex` or `fakeDelta` and whose rule no row or flow holds
   becomes, before it is deleted, a step of its family's flow through the exported API (begin-batch and accept-audit: `TestBracketFlow`; reset and archive: `TestResetFlow`; verify: `TestVerifyGateFlow`),
   or a row of the core table of its family when its rule is a choice over facts.
   A tier1 test outside `gitwrap_test.go` and `gitwrap_unix_test.go` is handled the same way (D4).
   A kept tier0 test that reaches real git, through a `Geometry` whose nil `Git` reads the repository or through a `gitkit` seed,
   moves to tier1 or into its family's flow, so no tier0 test reaches a git read through the geometry (D3); one that builds a `Geometry` and reads no git stays at tier0.
   Check it before the commit: run `lym gate test --no-carry --tier 0 ./internal/websterengine` and read the package's tier0 `git_calls` from `lym gate report --slug test-cut-webster`;
   when it is not 0, move the offending test as above and read it again.
   `batchfail_integration_test.go`'s `TestFailBatch_RecordsSuspectBlobs` goes the same way: its rule, failBatch recording each suspect path's worktree blob,
   is held by `recoverbatch_git_test.go`'s `TestRecoverBatch_SuspectEvidence`, which re-fails a batch over real git and asserts the flagged blob kept;
   where the deleted test asserts more of the blob, that assertion joins it.
4. Keep, under their names and with no expected value changed:
   `TestRun_RefusesBeforeSpawn` over `newRunFixture`; `recordbatch_git_test.go`, `recoverbatch_git_test.go` and `TestParentMergeBetweenForkCommitAndRecordBatch` (D5);
   `TestAcceptPendingAudit_ContractFiles` on `writesEngine`;
   `rebaseline_git_test.go`'s `TestRebaseline_AfterRecordBatchBoundBegunCard_Regression330`, which broke before and whose wiring no row reaches (card 8);
   `runwrites_test.go`'s `TestLoadRunWrites`, which holds the read of each session's writes through its recorded engine (card 2);
   the wrapper's boundary tests of `gitwrap_test.go` and `gitwrap_unix_test.go`, such as `TestOtherWorktrees`, `TestRepositoryProbes` and `TestCommitsNamedBy_OneBatchCheck`, on `gitwrapNewScratchRepo` (D4);
   and each test over the scripted master, starter or stopper, the scripted gate fixers, `shuttlefake` or `recordAudit` whose rule no row or flow holds, as a standing fake (D3).
   A standing-fake test keeps the fixture it runs on, its `fakeGit` and `fakeIndex` use included, since D3 keeps that part as a standing fake until the LLM stand-in exists;
   no such test moves onto a real-git fixture, which would change values it pins such as `fakeIndex`'s `deltaRanges`.
   A case that guards something critical keeps a row or stays asserted by a kept test.
5. Delete from `gitfake_test.go` every part of `fakeGit`, `fakeIndex` and `fakeDelta` that no kept test's fixture builds on;
   what `newRunFixture`, `newRecordFixtureOver`, `newRecoverFixtureOver` and `newBeginFixture` still need stays (D3).
   Delete every hub, scratch-repository and seed fixture builder the rig replaces, `newResetFixture`, `newSuspectFixture`, `reversedOrderFixture`, `suspectRepo`, `verifyGateRepo` and `newGateScenario` among them,
   and every helper, export of `export_test.go` and production function nothing calls after the cut (D4, `PATTERN-test-only-code`).
   When such a deletion shortens `internal/websterengine/runlevel.go` or `internal/websterengine/recoverbatch.go`, lower that file's entry in `cmd/lym#fileLengthRatchet` to the length it leaves,
   or remove the entry once the file is within the 1000-line cap.
   A builder a kept standing-fake test still calls stays with it: `newScratchRepo` stays while `parentmerge_test.go`, `recordbatch_git_test.go`, `recoverbatch_git_test.go` and `rebaseline_git_test.go` call it,
   as do `newRecordScenario`, `newRealRecordFixture` and `newSuspectScenario`.
   No test but the wrapper's boundary tests then calls `gitwrapNewScratchRepo` or the merge helpers of `gitwrap_test.go`.
6. `TestConfigTemplate` in `config_test.go` carries `//lym:seam internal/websterengine#Config`; when it is folded or deleted, the marker moves to the test that then reflects over `Config` (D7).
7. Rewrite the paragraphs of `internal/websterengine/doc.go` that describe the Git and code-index seams' tests, and add a paragraph on the rig, the flows and the core rows,
   naming no deleted fake.
8. Update `docs/research/no-fake-other-modules/webster-shed.md`'s `websterengine` rows: `fakeGit`, `fakeIndex`, `fakeDelta` and `gateFake`'s `verify`, `readLog` and `changedPaths` seams
   are gone bar the standing part, and name what holds the standing part.
   `docs/research/no-fake-other-modules.md`'s preamble `outcome` gains that the webster engine's git and code-index fakes went, bar the standing fakes, per `PATTERN-research-preamble`;
   its `status` stays `acted-on`, and its index entry in `docs/research/README.md` takes the same outcome line in the same change, as `PATTERN-research-preamble` holds.
9. Run the report again with the same command as the proof that no deleted test was the only holder of a rule;
   the change description's `websterengine` list names, for each deleted test file, the row or flow step now holding each rule it proved, or why it guards nothing (D7).

The package ends with fewer test lines and fewer top-level tests than its before figures in the overview, counting the tests cards 11 to 14 add.

**ImpactSummary:** Test-only across `internal/websterengine`'s `_test.go` files and its `doc.go`, plus the stand-in inventory, its preamble, its index entry and the file-length ratchet; production changes only by deleting functions nothing calls after the cut.

**Commit:** 15: Cut websterengine's narrow tests to the core rows and the broad flows
