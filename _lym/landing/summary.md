# battencli: replace narrow integration tests with broad flow tests

The integration tests of `internal/battencli` become a few broad flow tests.
Each one walks a whole flow, asserting at each step, mostly over one copy of a hub fixture.
`TestHubCatchUpFlow_NamesTheBranchOrRefWhoseObjectIsEmpty` still copies a hub per row,
because an empty loose object poisons the store that every worktree of a hub shares.

The reason is test cost: starting git processes while building per-test fixtures made this package one of the most expensive to test.
The package's integration run falls from 8,476 to 5,464 git processes, about 36%.
No production code changes.

One behaviour the old tests asserted is dropped:
a teardown resumed when only the records branch on origin is left, after which that branch is gone.
The teardown flow walks one pair and recreates the local branch before its final resume,
so covering this state would take another pair to tear down, at more git processes.

## Design

- The new `flowrig_integration_test.go` holds the shared hub templates and helpers.
  Each template is built once per test binary, and a flow walks its steps over a copy of one.
  The other files are named after the flow they drive, mostly `*flow_integration_test.go`.
- Steps within a flow depend on the state earlier steps leave, so they run in order and a subtest run alone may fail.
  A step restores shared state where a later one reads it, but some leave changes behind:
  the catch-up push step ends with the prime's records diverged,
  and the cancelled calls in `TestPassNetworkGate` run last because they leave a live pause.
- `TestPassNetworkGate` and `TestLandDeps_PullWithAnOwedLandingPush` now run their rows in order over one hub,
  where each row copied its own hub and most ran in parallel.
- `TestReadAgentActivity_ReadsLiveRunsAndTheWaitMarker` now also points `XDG_STATE_HOME` at a temporary directory,
  so an account registry seeded from its temporary home does not outlive the test.
- The test name cited in `pattern/PATTERN-pair-remote.md` and the study of test git-call sources under `docs/research/`
  are updated to match.

## To check

- The target was to at least halve the package's git processes, to 4,238 or fewer, and the 36% fall misses it.
  In `internal/battencli`, each flow still copies its own hub and runs some pair creations and teardowns itself;
  cutting those is left as follow-up work.

## Merge danger

**Door:** two-way
**Blast radius:** `battencli`
