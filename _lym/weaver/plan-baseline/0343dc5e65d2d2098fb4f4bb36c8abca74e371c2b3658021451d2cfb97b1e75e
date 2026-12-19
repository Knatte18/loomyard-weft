# Card 16 — pairteardown-rig-flow

**Create:**
- `internal/pairteardown/broadrig_test.go`
- `internal/pairteardown/endedpair_integration_test.go`
- `plan:internal/pairteardown_test#copyTeardownHub` -> `func copyTeardownHub(t *testing.T) *hubforge.Hub`
- `plan:internal/pairteardown_test#requirePairState` -> `func requirePairState(t *testing.T, h *hubforge.Hub, slug string, stands bool)`
- `plan:internal/pairteardown_test#TestTeardown_EndedPairFlow` -> `func TestTeardown_EndedPairFlow(t *testing.T)`

**Edit:**
- `internal/pairteardown_test#plainPairShape`
- `internal/pairteardown_test#primedPair`
- `internal/pairteardown_test#registerLiveProcess`
- `internal/pairteardown_test#holdRunLockFromLiveProcess`

**Uses:**
- `internal/pairteardown#New`
- `internal/pairteardown#RemoveOrphanPair`
- `internal/pairteardown#RemoveBenchPairs`
- `internal/pairteardown#HandOverOwnedElsewhere`
- `internal/pairteardown#PushRun`
- `internal/hubforge#CopyHub`
- `internal/hubforge#CopyRegistered`
- `internal/hubforge#AddPair`
- `internal/hubforge#Registration`
- `internal/fabricengine/broadrig_test.go`

**Extends:**
- `docs/benchmarks/test-cut-landing-fabric.md`

**After:**
- `15-pairteardown-rules`

**Intent:**
Give `internal/pairteardown` its one rig (D5) and the broad flow D6 names; card 21 deletes the narrow tests and stand-ins it covers.

The rig, `internal/pairteardown/broadrig_test.go`, is an untagged support file of the external test package `pairteardown_test` carrying the `!windows` build constraint the package's other external flow files carry,
since `internal/hubforge` depends on `pairteardown` (D5).
`plainPairShape` and `primedPair` move into it from `handover_integration_test.go`, and `registerLiveProcess` and `holdRunLockFromLiveProcess` from `leftover_integration_test.go`;
their callers keep calling them, and card 21's deletions leave them standing in the rig.
`copyTeardownHub` copies the plain pair template, which has an origin; `requirePairState` asserts whether a pair's two worktrees and branches stand.

`TestTeardown_EndedPairFlow` is a tier1 test of `pairteardown_test` (`tiergate.Require(t, 1)`), entering through `pairteardown.New` and the exported verbs.
It lives in `internal/pairteardown/endedpair_integration_test.go`, a `tier1` file with the `!windows` constraint, since the rig's support file holds no test function.
It runs `t.Run` steps over one hub:
an ended pair torn down over a hub with an origin, its tips archived and its worktrees and branches gone;
the busy refusals reached through real state (a live process holding the run lock through `holdRunLockFromLiveProcess`, a held driver lock), each leaving the pair standing;
the skip of the driver checks for a pair whose board claim is `done`, and the claim's settlement after a removal, asserting the status `settleBoardClaim` writes, since a claim refuses nothing;
leftover, orphan and bench removal through `RemoveOrphanPair` and `RemoveBenchPairs`, and the removals of a review pair, which `TestRemovalsOfAReviewPair` holds today;
the hand-over through `HandOverOwnedElsewhere` and `PushRun`;
and the run read over the pair's records.
It asserts outcomes and repository state, never message text (D6).
The existing tier2 test of a live strand, `teardown_integration_test.go`, stays (D6).

The flow raises the package's count before its cut card: run `lym gate baseline raise github.com/Knatte18/loomyard/internal/pairteardown --reason <why>` naming it and its subtest calls, and add the line to the figures file (D8).

**ImpactSummary:** Test-only inside internal/pairteardown: the hub shape and template move from handover_integration_test.go into the new rig file, their callers unchanged, and one tier1 flow is added.

**Commit:** 16: Add pairteardown's rig and its ended-pair flow
