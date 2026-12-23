# gatecli tests: share fixtures and fold repeated live flows

The tests of `internal/gatecli` start fewer processes and git calls and guard the same risks.
No production code changes.

One full run of the package's tests on the same machine, before and after:

| | Before | After |
|---|---|---|
| Tests discovered | 1,438 | 1,432 |
| Processes started | 3,140 | 2,899 |
| Git calls | 2,845 | 2,608 |

## What changed

- **Scope flow.** `TestGateTest_ScopeFlows` was the costliest test.
  It now restores the prime worktree only after a step that changed it, and steps that repeated a call are folded together.
  Git calls in its repositories fall from 577 to 474.
- **Red-first tables.** The python and typescript rows run in turn over one seeded hub per table, instead of a hub per row.
- **Smaller fixtures.** The inert-carry rows share one repository, and so do the farm fallback rows that need a clean one.
  The detached-runner and `BuildWorktree` steps use the hub their flow already has.
- **A race in a test.** The fallback row that runs a farm-skipped test locally beside the farm run could fail,
  because the scripted farm run could end before the local start was recorded; it did so in the "before" run, by 0.12 ms.
  The farm run now waits for a file the local command makes. The assertion is unchanged.

## Design decisions

- **Two live calls are gone, not moved.**
  One ran a .NET `diff_only` tier over a change no test class names;
  the other ran `--card` with no edited test file.
  What each should run is held by table rows in `internal/gatecore/scope_test.go` and `internal/gatecli/tiers_test.go`.
- **Edits made during a run.** One call now covers both ways a tier can change the tree, where two did before.
  The first tier leaves a file edited and the second commits it, so each is caught by a different read of the worktree.
- **Rows that no longer run in parallel.** The red-first and inert-carry rows share a worktree, so they run one after another.
- **Left alone.** The live farm tests keep their farms and their cost:
  they are the next largest group, and other work is changing the same files.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
