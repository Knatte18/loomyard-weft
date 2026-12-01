# fabricengine tests: fewer git spawns, more tests in parallel

`internal/fabricengine` sets how long its test run takes, and two things drag on it:
the git processes its hub fixtures start, and the top-level tests that cannot run in parallel.
Go runs every serial top-level test first, one after another, before it starts any parallel one.
This change cuts both, without changing what any test asserts.

## TestAnchorChange copies its pair from a template

Almost every row of `TestAnchorChange` copied the anchor hub and then added the pair `mover` to it with `hubforge.AddPair`.
Each of those adds starts its own run of git processes, ending in a push of both new branches.
A second registration, `anchorMoverTemplate`, builds the same hub once per test binary.
It commits `sub/` and `other/` on the prime and then forks `mover`, in the same order the rows used,
so every row's start state is the one it had before.
The rows that moved `mover` now copy that template, which costs a file copy.
The no-op row and the integration rows keep the hub with no pair, since they fork their pairs after re-anchoring the prime.

## The push recorder is scoped to a fixture

`swapPushRecorder` replaced the package-level `spawnDetachedPushFn` for the whole process.
So every test that recorded a push had to be serial: the three partial-commit tests, seven commit tests, `TestSpawnStatusPush` and `TestReconcile_RecordsMarkersOfMarkerlessWefts`.
Now the test binary's `init` in `export_test.go` sets the seam once, to a dispatcher.
`swapPushRecorder(t, root)` registers a recorder for a directory the test owns: its hub's path, or the parent of the commit fixture's warp checkout.
The dispatcher sends a push to the recorder whose root holds the request's records or code path,
and spawns any other push through `SpawnDetachedPush` as before.
The recorder is dropped on cleanup.
Those tests, and their rows that each build their own fixture, now call `t.Parallel`.
`TestSpawnStatusPush`'s rows still share one hub and one recorder, so they run in turn inside the parallel test.
`TestRemove_TeardownLockAgainstThePairsPush` passes its hub's root too, and stays serial for its other process-wide hooks.
The offline rows of `TestCoalesceFlagged_PendingFlags` still swap the variable directly inside a serial test, and they restore the dispatcher.

## Design decisions

- No package split. The earlier shard measurement showed that more processes did not shorten the wall,
  and a split comes only after these levers, and only if a measurement on a quiet machine shows it helps.
- No production code changes. The seam stays a package variable, and only the test binary routes it,
  so this adds no per-instance hook to `Fabric` or `Topology` for a test's sake.
- No timing figures are claimed here. The effect on the package's wall needs a measurement on a quiet machine.
- Still serial: the tests that install the network gate, the pause gate, the logger output, the run-record paths or package-level hooks such as the tag-push, teardown and seed-push hooks.
  Moving those hooks onto the `Topology`, as the anchor hooks already are, is the next lever and is not part of this change.

## Merge danger

**Door:** two-way
**Blast radius:** fabricengine
