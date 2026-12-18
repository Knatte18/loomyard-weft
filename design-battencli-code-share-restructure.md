# Fold battencli verb runs that its census shows as its git bulk

`battencli-code-share-restructure` · Task · enhancement, batten, testkit · draft

Depends on: [`abandon-held-run-hangs`](design-abandon-held-run-hangs.md), [`batten-fabric-test-restructure`](design-batten-fabric-test-restructure.md), [`dobby-runs-in-process`](design-dobby-runs-in-process.md)

## Seen

After batten-fabric-test-restructure, `internal/battencli` still started 9,300 tier2 git processes, and its fixture git is already on shared templates: the bulk is the code under test. The census on that run named `TestWorktreeCreate_ForksFromTheBeam` (587 code), `TestBattenIntegration_RowsSeedChild` (553) and `TestBattenIntegration_RowsFourRowRun` (480) as the heaviest.

## Idea

Fold repeated verb runs in those flows into fewer broad tests, or move the decisions they repeat to tier0 rows, and count again with `internal/testkit/costkit`s `-costkit.git-census` flags.