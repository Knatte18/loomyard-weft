```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each critical behaviour the diff adds or fixes, I name the test that pins it and flag narrow or redundant tests.

**Per critical behaviour, the test that pins it**

1. **A pass is recorded in the hub record as well as the worktree record**, and it is not recorded when the tree moved or the tier is `carry: false`. Pinned by the `TestGreenRunRecordPass` rows, which now assert the hub record's entry count (`internal/gatecli/green_integration_test.go:351-353`).
2. **A pass in the hub record carries in another worktree on the same tree, under Finalize's exact-tree lookup.** Pinned by the subtest "a pass the hub record holds carries in another worktree on the same tree". It calls `openGreen(..., gateslot.FinalizeGateKey)` and then `covered(..., exactTree=true)` (`green_integration_test.go:303-321`).
3. **A call outside a hub reads no hub entries.** Pinned by the `alone` assertion in the same subtest (`green_integration_test.go:319-321`).
4. **A hub write keeps every entry of the newest `hubGreenTreesKept` trees, its own tree's included, and drops older trees.** Pinned by the `TestGreenRecord` subtest "a hub write keeps every entry of the trees written last and drops the older trees" (`internal/gatecli/green_test.go:374-402`).
5. **The `joined` refactor of `with` keeps how worktree entries merge.** Still pinned by the existing `TestGreenRecord` merge row ("a package entry joins the key's packages, and a whole entry replaces them…"), which reaches `joined` through `recordGreen` → `with`. That row is unchanged.
6. **Fix `407f7c13e`: a reused pass is listed once when both records hold its package entry.** Pinned by the step "an --all run after a narrowed pass of the same tree runs the rest and names both runs" (`internal/gatecli/scopes_integration_test.go:1500-1508`). That step runs in a hub, since `scopesHub.removeGreen` resolves `f.hub.Location`, so both records hold the `./lib` package entry. Its check `slices.Equal(run.ReusedFrom, []string{firstLog})` fails if `runsCovering` lists the log twice.
7. **Fix `ac7bc08f9`: the scopes flow resets the hub record between steps.** The flow's own later steps pin it: each step that calls `removeGreen` and expects a full run would see the hub record carry tiers if the reset broke (`scopes_integration_test.go:437-447`).
8. **A Finalize call never stands on an inert carry from the hub record.** Pinned by the existing exact-tree filter in `covered` (`green.go:299`), which the subtest in item 2 drives with `exactTree=true`. The hub record has no inert-carry writer: `recordInertCarried` writes only `g.path` (`green.go:597`).

**Narrow, redundant or loosened tests**

- The new hub subtest in `TestGreenRunRecordPass` covers a behaviour no row covers: a second repository read against a shared hub record. Its outside-a-hub check is folded into it rather than added as a test of its own. It is not redundant.
- The hub prune row is a subtest inside the broad `TestGreenRecord`, not a new top-level test.
- The `removeGreen` call added before the prime call in `TestGateTest_CardScope` (`scopes_integration_test.go:1062-1063`) changes setup only. The `f.wantArgs` assertion after it is unchanged, so no check is loosened.

**Findings:** none.

**Tool calls**

1. Grep of `ReusedFrom`/`reusedFrom`/`carriedRuns` in the `gatecli` tests, plus the test-function list: to find which test, if any, pins the `runsCovering` dedup. The manifest held no test bodies.
2. Read of the `green_test.go:100-180` subtract and covered table rows and the `test_integration_test.go:985-1015` carried-record test: to check whether any row holds two entries naming one run.
3. Read of the `scopes_integration_test.go:1488-1510` step and `git show --stat` of the two fix commits: to confirm that the step asserting `ReusedFrom == [firstLog]` runs in a hub, and which files each fix touched.

I created no throwaway repositories.
