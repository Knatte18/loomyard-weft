# Fold repeated create runs in internal/battencli's heaviest flows

`internal/battencli` was among the heaviest test packages by git processes, and most of them came from the code under test, not from fixtures.
This change folds the repeated worktree-create runs in its three heaviest flows into fewer tests that assert the same things.
No production code changes.

## What changes

- `TestWorktreeCreate_ForksFromTheBeam` (`beamfork_integration_test.go`):
  - The member that was created twice, once to check it forks from the beam and once more with the armed run, is now one subtest.
  - The "member resumed over a complete pair while its beam holds" step reuses the pair that subtest made, instead of making a `crashed` pair of its own.
    It fails loudly if that pair is missing, so the subtest order cannot silently drop the coverage.
  - The grouping-project step no longer creates a pair.
    It calls `beamForkParent` and checks that the fork parent is the prime and that origin is never probed.
    Other create tests already make and assert a pair forked from the prime.
  - The seeded board loses the `m` and `crashed` tasks.
- `lifecycle_integration_test.go`:
  - The Seed-Child steps for a child's seed, the real status read, the run-setting write and the prime's committed batten records are merged into one `SeedChild_SeedsTheChildFromItsOwnEntryOverPrimesBattenRecords` step.
    It makes one pair where those checks made several.
  - The closed-key refusal stays a separate step, `SeedChild_RunSettingTheLocalLayerClosesStandsItStuck`, since it needs its own board entry.
  - The four-row run now runs once over a `darn` task instead of once per recipe a child may run.
    No row after Seed-Child reads the recipe, so one run covers those rows for every recipe.
- `recordleak_integration_test.go` is deleted.
  Its two checks, that a pair does not inherit the prime's committed batten records and that the real status read of a fresh pair reports absent, now live in the merged Seed-Child step.
  `commitPrimeBattenRecords` moved to `lifecycle_integration_test.go` with them.
- `docs/research/test-git-call-sources.md` and its entry in `docs/research/README.md` record the outcome.

## Figures

Git processes, before on tree 9c7c8085e and after from a test run of `./internal/battencli` with the `internal/testkit/costkit` git census flags.
The first three rows count code-under-test processes; the last row counts every git process of the package.

| Flow | Before | After |
| --- | --- | --- |
| `TestWorktreeCreate_ForksFromTheBeam` | 587 | 381 |
| `SeedChild` group of the rows test | 553 | 242 |
| `FourRowRun` group of the rows test | 480 | 245 |
| `internal/battencli`, all git processes | 9,300 | 8,476 |

The package fall also includes other changes made since tree 9c7c8085e, so the three flow figures are the direct measure of this change.
No run was made on the merge base.

## To check by hand

- That no assertion was lost in the merge of `recordleak_integration_test.go` into the Seed-Child step.
  The old file's two checks and the three that were folded in should each appear as an assertion in the new step.
- That the reused pair in "member resumed over a complete pair while its beam holds" is reliably made earlier in `TestWorktreeCreate_ForksFromTheBeam`.
  The precondition check fails the test if it is not.

## Merge danger

**Door:** two-way
**Blast radius:** battencli
