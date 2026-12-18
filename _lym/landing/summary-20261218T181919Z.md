# Fold repeated create runs in battencli's heaviest test flows

`internal/battencli`'s heaviest tests spent most of their git on the code under test.
Several of them made a pair only to assert something another run in the same flow had already made.
This change folds those runs, so each of the three heaviest flows makes fewer pairs and asserts the same behaviour.

## What changes

- **`TestWorktreeCreate_ForksFromTheBeam`** makes four pairs in place of six.
  - One member, armed from the beam while the prime is dirty, shows that a member forks from its beam.
    The same member's complete pair is then resumed while its beam holds, which removes the pair and refuses the member.
    Before, two more members each made a pair for one of these assertions.
  - The grouping-project task's fork parent is read through `beamForkParent`, with no pair made.
    Every other create test in the package already makes a pair forked from the prime.
- **The `SeedChild` group of `TestBattenIntegration_Rows`** makes two pairs in place of five.
  `SeedChild_SeedsTheChildFromItsOwnEntryOverPrimesBattenRecords` runs Worktree-Create and Seed-Child once,
  for a task with a run setting over a prime that has committed batten records.
  That one run asserts what four steps asserted before:
  - the seed agrees with the child's own bootstrap;
  - none of prime's batten records leak into the pair;
  - the real status read of the fresh pair reports its status absent;
  - a valid run setting lands in the pair's untracked local layer.

  The closed-key run setting keeps its own step.
  `recordleak_integration_test.go` is removed, and its helper moves into `lifecycle_integration_test.go`.
- **The `FourRowRun` group** runs the whole row list once, for a darn task, in place of once each for tapestry and darn.
  No row after Seed-Child reads the recipe, and the Seed-Child flow above covers a tapestry task.
  `childDriverKind`'s and `childRecipeSupported`'s own unit tests cover the per-recipe choices.
- `docs/research/test-git-call-sources.md` and its index entry record the fall below.
  The study stays open for the rest of `internal/battencli`'s code-under-test share and for `internal/fabriccli`.

## Measured git processes

Before: the census on tree `9c7c8085e`.
After: one census run of the package at its heaviest test level on this change's tree, run locally with `-parallel 1`.

| test | code git before | code git after |
|---|---|---|
| `TestWorktreeCreate_ForksFromTheBeam` | 587 | 381 |
| `TestBattenIntegration_Rows/SeedChild` | 553 | 242 |
| `TestBattenIntegration_Rows/FourRowRun` | 480 | 245 |

The three flows together fall by 752 code git processes.
Across the package, git processes went from 9,300 to 8,476, every test passing.
The package total also includes other changes made since tree `9c7c8085e`.

## Design decisions

- No production code changes.
  The folds reuse the pairs a flow already makes, and change none of the behaviour the tests assert.
- The grouping-project step now asserts the fork parent and no longer reads a made pair's origin record.
  The first commit records this narrowing in a `Loosened-Check` trailer.
- No before census was run on this change's base.
  The earlier census on tree `9c7c8085e` gives the before figures.

## Merge danger

**Door:** two-way
**Blast radius:** tests
