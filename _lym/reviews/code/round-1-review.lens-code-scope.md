```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the decision that asks for it, and each decision to the changes that build it.

**Decisions**

- **G1** (board entry `## Goal`, Idea, first half): fold repeated verb runs in `TestWorktreeCreate_ForksFromTheBeam`, `TestBattenIntegration_RowsSeedChild` and `TestBattenIntegration_RowsFourRowRun` into fewer broad tests, or move the decisions they repeat to tier0 rows.
- **G2** (board entry `## Goal`, Idea, second half): count again with `costkit`'s `-costkit.git-census` flags.
- **A1** (Added after Discussion, parent, 2026-12-18): make one local after-census call, take the before figures from the entry's census on 9c7c8085e, and run no before census.

**Per change**

- **C1** — `beamfork_integration_test.go`. The member `m` and the subtest `RunArmedFromTheBeam…` merge into `RunArmedFromTheBeamForksTheMemberFromItWhileThePrimeIsDirty`. The resumed-member subtest reuses `armed` in place of `crashed`. The grouping-project subtest reads `beamForkParent` and makes no pair. `wantHeldRefusal` and `heldAtFinalize` move up, and `primeName` is dropped. Traces to **G1**.
- **C2** — `seedBeamBoard` drops the board entries `m` and `crashed`, and its doc comment and the test's function comment are updated. Forced by C1.
- **C3** — `lifecycle_integration_test.go`. Four steps merge into `stepSeedChild_SeedsTheChildFromItsOwnEntryOverPrimesBattenRecords`: the seed-agrees step, the valid run-setting subtest, `RealReadStatus_OnAFreshPair…` and the two record-leak steps. `recordleak_integration_test.go` is deleted. Traces to **G1**.
- **C4** — `commitPrimeBattenRecords` moves into the lifecycle file. The new helper `setRunSettings` lifts the inline board upsert, which both remaining run-setting steps call. Forced by C3.
- **C5** — The closed-key subtest becomes its own step, `stepSeedChild_RunSettingTheLocalLayerClosesStandsItStuck`, and the group list in `TestBattenIntegration_Rows` is updated. Forced by C3, since its valid-setting sibling folded away.
- **C6** — The lifecycle file header now names the merged step in place of the removed `RealReadStatus_` steps. Forced by C3, because it makes the old header stale.
- **C7** — `stepFourRowRun_SeedsChildCommitsAndTearsDown` runs the row list once, for darn, and `fourRowRunForRecipe` is removed. Traces to **G1**.
- **C8** — `docs/research/test-git-call-sources.md` preamble and the `docs/research/README.md` index entry record the after-census and keep the study open. Traces to **G2** and **A1**. `PATTERN-research-preamble` also forces it, since this change acts on the study.

**Per decision**

- **G1**: built by C1, C3 and C7. The diff takes the fold option and moves no decision to tier0 rows; the entry offers either, so folding alone satisfies it.
- **G2**: built by C8. The run itself left `.lym/scratch/battencli-census-after.jsonl`, which holds 8,476 start events.
- **A1**: built by C8, which compares against 9c7c8085e's figures (587, 553, 480; package 9,300), and by the summary's statement that no before census was run.

**Findings**

None. Every change traces to G1, G2 or A1, or is an edit a traced change forces, and every decision has a change that builds it.

Tool calls: none. I created no throwaway repository.
