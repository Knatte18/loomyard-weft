# fabricengine: replace the narrow tests with broad flow tests

`internal/fabricengine`'s test suite becomes a few broad tier1 tests over real hubs built through `internal/hubforge`, one per action kind family or flow shape.
Every other engine test is deleted, narrow helper tests included.
Production code does not change beyond comments, so a later engine rewrite can be measured against the same tests.

## What changes

New broad tests, on top of the add, remove, checkout and detach, prune and cleanup, and lock tests already present:

- `TestReconcile_RepairsALocalHubAndSettlesItAgainstOrigin` covers reconcile on a local hub and against origin.
- `TestCloneHub_BuildsAHubFromItsOriginAndReplacesAStandingOne` covers a fresh clone and an adopting one.
- `TestPull_FastForwardsBothSidesAndHandlesARewrittenOrigin` covers the fast-forward and the rewrite.
- `TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection` covers success and the rejection classes.
- `TestCommit_CommitsOnlyTheNamedPathsAndRecordsEachCommit` covers commit of records, scoped.
- `TestMerge_LandsAPairOnItsParentAndHandsTheTipsOver` covers landing and handover.
- `TestTakeOverRun_MovesARunToThisMachineOrRefusesWithNothingMoved` covers takeover.
- `TestDestructionGate_RefusesOrActsPerCheck` runs the destruction gate's four checks as one table through the exported verbs that destroy.
- `TestRequiredSeams_RefuseAVerbBeforeItActs` covers a required seam left unsupplied.

`TestEngineTests_StayWithinTheBuilderCallCap` and its counter's self-test `TestBuilderCalls` stay as the cap's guard.
`builderCallCap` drops from 1975 to 64, the total the cap test counts over the remaining files, under the limit of 400.
The package keeps 18 top-level tests, under the limit of 60.

The shared rig in `broadrig_test.go` gains a counting-run switch.
With `FABRICENGINE_TRACE2_ROOT` set to an absolute directory, each verb call a broad test makes through `traced` writes git's trace2 events to its own directory, `<root>/<test name>/<call number>-<verb>`.
The directory is set for that call alone, and a detached child the call starts inherits it.
The run must use `-parallel 1`, because the variable is process-wide.
With the variable unset, `traced` only makes the call.
Fixture git processes carry `gitkit.FixtureGitEnv`, which the trace records, so a count can leave them out.
The rig's header documents the switch.

Outside the tests:

- `cmd/lym/cwdmutation_test.go` drops the deleted `coalesce_integration_test.go` from its subject list and watch line.
- Comments in `internal/fabricengine`'s production files, `doc.go`, `internal/hubforge`, `docs/overview.md`, two patterns and the fabric sandbox suite doc no longer name tests or hooks that are gone.
  `doc.go`'s test-layout paragraph now describes the broad tests and the counting run.

## Design decisions

- The tests drive only the exported API.
  The lock-wait test hook is their one seam, and they assert through engine-exported errors and `internal/fabriclayout` mutation kinds.
- A rule a core row decides is not tested here: `internal/fabriccore` holds it as a table row.
- A lock with no exported holder gets no interleaving test, only the flow tests of the verbs that take it.
- A new git effect extends the broad test of its family rather than adding a test.

## To check

- The push test does not cover every rejection class the engine distinguishes; one class is not exercised by `TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection`.
- A counting run, `FABRICENGINE_TRACE2_ROOT` set with `-parallel 1`, was not run here.
- The `tier1` time of the package was not measured here.
- The deleted tests pinned many behaviors the broad tests do not reach by name.
  Skim the deleted file list for any behavior without a core row or a broad test that you want kept.

## Merge danger

**Door:** two-way
**Blast radius:** fabricengine
