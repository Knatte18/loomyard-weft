```yaml
lens: repo-invariants
outcome: reported
```

Lens repo-invariants: for each card, check the seam tests, the tier tags of new test files, any doc or PATTERN text the card falsifies, and whether its gate can pass in card order.

**Per card**
- **Card 1:** no code. Every check holds.
- **Card 2:**
  - Seam: no `Deps` field is added. Held.
  - Tier: `finalizesteps_test.go` and `leaf_enforcement_test.go` are tier0, and `testmain_test.go` is a support file. Held. The leaf test's `//lym:guard` and `//lym:watch` markers match the model `internal/fabriccore/leaf_enforcement_test.go:13-24`.
  - Docs: the card edits `landingshed/doc.go`, adds the landingcore section to `PATTERN-leaf-packages.md` and the row to `docs/overview.md`, and adds landingcore to `landingshedAllowedImports`. Held.
  - Order: the ending-helper re-sign runs into callers outside the card. That belongs to the affected-set lens, so it is not judged here.
- **Cards 3–7:**
  - Tier: every new test file is tier0. Held.
  - Docs: `landingcore/doc.go` is extended. The `landingshed/doc.go` passages card 4 names are edited. Held.
  - Ratchet: cards 3, 6 and 7 do not touch `finalize.go`. Their members live in `finalize_queue.go`, `finalize_join.go`, `finalize_batch.go`, `finalize_gather.go`, `finalize_pr.go`, `prreview.go`, `parentguard.go`, `premerge.go` and `aheadalign.go`. Held.
- **Card 8:**
  - Tier: the rig is described as an untagged support file. No file is named for the tier1 test `TestFinalize_LandsALocalLandingAlone`. Broken (F3).
  - Docs and seams: none apply. Held.
- **Card 9:** the test count falls by three, and the later raises are conditional. Held.
- **Card 10:** `ownership_test.go` is tier0. The count raise is conditional. Held.
- **Card 11:** the new test goes into the existing tier0 file `hostrun_test.go`. Held.
- **Card 12:** both new test files are tier0, and the card edits `fabricengine/doc.go`. Held.
- **Card 13:** both new test files are tier0, the card edits `fabriccore/doc.go`, and the deleted `TestRemoveVerdict` appears in no PATTERN text. Held.
- **Card 14:** the move from `hubtemplates_integration_test.go` holds. No file is named for the tier1 test `TestCommand_PairLifeFlow`. Broken (F3).
- **Card 15:** `rules_test.go` is tier0 in package `pairteardown`. Held.
- **Card 16:** the rig's `!windows` constraint matches `handover_integration_test.go:1`. No file is named for the tier1 test `TestTeardown_EndedPairFlow`. Broken (F3).
- **Card 17:** `pushrules_test.go` is tier0, and `fabric-batten.md` is extended. Held.
- **Card 18:**
  - Tier: the rig is package `gitrepo`, but the five flows are `gitrepo_test`. They cannot share the one file the card creates, and the card names no second file. Broken (F3).
  - Order: the card's gate can pass from the state cards 1–17 leave. Held.
- **Card 19:** no code. Held.
- **Card 20:**
  - Tier: `builderbudget_test.go` is tier0. Held.
  - PATTERN: `TestFinalize_PullRequest`, which `pattern/PATTERN-tent-exits.md:74` names, is kept in `finalize_pr_test.go` by step 2. Held.
- **Card 21:**
  - Docs: `pattern/PATTERN-run-fsm.md:21` and `:70` name `TestReadRun` and `TestPushRun_HandsOverOnATakeover`, which the card deletes. Broken (F1).
  - Docs: the production comment at `followup.go:21` names `TestReadRun`. Broken (F2).
- **Card 22:**
  - PATTERN: `pattern/PATTERN-tent-git-writes.md:169` names `TestSandboxedRoleGuard` in `fabriccli/roleguard_test.go`, and the card deletes by the report. The card keeps the role guard's table, so this holds only if that test survives (F1).
- **Card 23:**
  - Docs: `pattern/PATTERN-tent-git-writes.md:116` names `TestOwnBranchPlumbing` and `:172` names `TestMergeTree_InsideATentLeavesTheStoreUnchanged`. Both are per-operation tier1 tests the card folds into `TestLocalWritesFlow`. Broken (F1).
- **Card 24:** no code. Held.
- **Test count across the plan:** each package's count rises before its cut card, and each card raises its baseline where the count rises. Held.

**Findings**

- **F1.** MEDIUM, consistency. Location: `_lym/plan/21-pairteardown-cut.md` and `_lym/plan/23-gitrepo-cut.md` (card 22 too, by its report-driven deletion).
  - Summary: the deletion cards name no PATTERN background whose "Held by" list names a test they delete or fold. The rule text would then name tests that no longer exist, and no card updates it.
    - Card 21 deletes `TestReadRun` and `TestPushRun_*`, which `pattern/PATTERN-run-fsm.md` names at lines 21 and 70.
    - Card 23 folds `TestOwnBranchPlumbing` and `TestMergeTree_InsideATentLeavesTheStoreUnchanged`, which `pattern/PATTERN-tent-git-writes.md` names at lines 116 and 172.
    - Card 22's report may delete `TestSandboxedRoleGuard`, which the same file names at line 169.
  - Fix: add the PATTERN files to each card's Edit targets and rename the holders to the row or flow step that replaces each test. Alternatively, keep each named test.
  - Evidence: `pattern/PATTERN-run-fsm.md:21,70`; `pattern/PATTERN-tent-git-writes.md:116,169,172`.
- **F2.** LOW, consistency. Location: card 21, `internal/pairteardown/followup.go:21`.
  - Summary: the comment reads "TestReadRun pins runShedRow against the recipe package's value." Card 21 deletes `TestReadRun`. Only `TestReadRun_RowNamesMatchTheBattenRecipe` may stay, and the card's Intent does not mention the comment.
  - Fix: card 21 rewrites the comment to name the test that keeps that pin.
  - Evidence: `internal/pairteardown/followup.go:21`.
- **F3.** MEDIUM, design. Location: cards 8, 14, 16 and 18, their Create lists.
  - Summary: each card creates only `broadrig_test.go`, which it calls an untagged support file. Each also creates tier1 flow tests but names no file for them.
    - A support file holds no test function and names no tier (`PATTERN-test-speed`), and the model rig `internal/fabricengine/broadrig_test.go` holds no `Test` function.
    - In card 18 the rig is package `gitrepo` and the flows are `gitrepo_test`, so the flows cannot sit in the rig at all.
  - Fix: each card adds a tier1 flow file to its Create list, such as `internal/gitrepo/flows_integration_test.go` in package `gitrepo_test`, and the matching files for cards 8, 14 and 16.
  - Evidence: the card 8, 14, 16 and 18 Create lists; `internal/fabricengine/broadrig_test.go` (package line only, no `func Test`); `pattern/PATTERN-test-speed.md`, the support-file bullet.
- **F4.** LOW, consistency. Location: the plan overall (cards 20–23).
  - Summary: the study `docs/research/test-git-call-sources.md` is `status: open`, and its outcome lists cuts to these packages' tests, `pairteardown` included. No card updates its preamble or index entry, though `PATTERN-research-preamble` asks a change that acts on a study to do so.
  - Fix: whether the task acts on this study is a judgment call. If it does, card 22 extends that preamble beside the `no-fake-other-modules.md` one.
  - Evidence: `docs/research/test-git-call-sources.md:1-14`.

**Tool calls**
1. A grep for the names of deleted or moved tests and fakes outside their own test files, to find docs, comments and PATTERN text that cite them. The manifest held none.
2. Reads of `PATTERN-run-fsm.md` lines 15–25 and 62–74, `followup.go` lines 15–24, the test mentions in the touched packages' `doc.go` files, and the shape of `fabricengine/broadrig_test.go`, to confirm what call 1 hit.
3. A grep of `pattern/` and `PATTERN.md` for tests named as holders in the six packages, since that text was not in context.
4. Reads of `PATTERN-tent-git-writes.md` and `PATTERN-tent-exits.md` lines, plus the location and tier of each test they name, to tie those tests to cards.
5. A read of the markers in `fabriccore/leaf_enforcement_test.go` and the build constraints of the pairteardown test files, to check the models cards 2 and 16 copy.

I created no throwaway repositories.
