# Fold ideengine's tests into broad flows that build each hub once

Most of `internal/ideengine`'s test processes, all of them git, came from hubs and pairs built per subtest or step.
Its tests now run as a few broad flows that build each hub once and check many outcomes on it.
The package is the pilot named in `docs/benchmarks/test-package-cost-ranking.md`.
Only test files change.

| `internal/ideengine` | Before | After |
|---|---|---|
| Processes | 1073 | 597 |
| Git calls | 1073 | 597 |
| Top-level tests | 11 | 8 |

The package's cost baseline is not edited here: it follows the package down when the change lands.

## What a reviewer should know

- `TestFabricVerbsRegenerateTheWorkspaceFiles` replaces the fabric-verb, regeneration and `--reset` clone tests.
  Its steps on the shared hub build on each other, so a failed one ends the test, and the checkout step runs last.
  The `--reset` clone step runs first, over a one-repository hub of its own.
- `TestSpawnScenario` now holds both anchors, as the `RepoRootAnchor` and `SubdirectoryAnchor` groups.
  At the repo root the task and beam steps share one pair, which turns beam partway through.
- `TestMenuScenario` reuses its child worktrees across steps.
- The package's own `anchorChangeTemplate` hub is gone: the anchor-change step re-anchors a pair of the shared hub.

## To check by hand

- The check that a removed beam's workspace file is deleted now goes through `Topology.Remove`, not `RemoveLocal`.
  A Spawn step's cleanup now calls `RemoveLocal`, without asserting what it regenerates.

## Merge danger

**Door:** two-way
**Blast radius:** ideengine
