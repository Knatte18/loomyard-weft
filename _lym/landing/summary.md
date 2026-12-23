# gatecli tests: share fixtures and fold repeated live flows

The tests of `internal/gatecli` start fewer processes and git calls.
The package was among the costliest to test.
No production code changes.

One full run of the package's tests on the same machine, before and after:

| | Before | After |
|---|---|---|
| Tests discovered | 1,438 | 1,432 |
| Processes started | 3,140 | 2,899 |
| Git calls | 2,845 | 2,608 |

## What changed

- **Scope flow.** `TestGateTest_ScopeFlows` now restores the prime worktree only after a step that changed it,
  and steps that repeated a call are folded together.
  Git calls in its repositories fall from 577 to 474.
- **Red-first tables.** The python and typescript rows run in turn over one seeded hub per table, instead of a hub per row.
- **Smaller fixtures.** The inert-carry rows share one repository, and so do the farm fallback rows that need a clean one.
  The detached-runner and `BuildWorktree` steps use the hub their flow already has,
  so the abandoned-run check reads only the records started after its step began.
- **A race in a test.** The fallback row that runs a test locally beside the farm run could fail,
  because the scripted farm run could end before the local start was recorded; it did so once, by 0.12 ms.
  The farm run now waits for a file the local command makes.
  The assertion is unchanged.
- **Research notes.** `docs/research/test-cut-fault-study.md` and its index entry record this cut.

## Design decisions

- **Two live calls are gone, not moved.**
  One ran a .NET `diff_only` tier over a change no test class names;
  the other ran `--card` with no edited test file.
  Table rows in `internal/gatecore/scope_test.go`, `internal/gatecli/tiers_test.go`
  and `internal/gatecli/cardtiers_test.go` hold what each should run.
- **Edits made during a run.** One call now covers both ways a tier can change the tree, where two did before.
  The first tier leaves a file edited and the second commits it, so each is caught by a different read of the worktree.
- **Rows that no longer run in parallel.** The red-first and inert-carry rows share a worktree, so they run one after another.

## To check by hand

- **Live farm tests left alone.** `TestFarmLeaseFlowsOnOneLiveFarm` and `TestFarmWorktreeFlowsOnOneLiveFarm`
  in `internal/gatecli/farmrun_integration_linux_test.go` start a farm each.
  The flows within each already share one farm, and they were split over two on purpose,
  because one farm made one long serial flow.
- **The .NET `--card` call.** In `internal/gatecli/scopes_integration_test.go`, check that it runs over an unedited tree:
  over an edited one, a call that derived its scope from the diff and not from the card's target would pass.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
