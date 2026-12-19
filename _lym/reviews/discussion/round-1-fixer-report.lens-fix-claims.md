```yaml
lens: fix-claims
outcome: reported
```

fix-claims lens: checking that each claim the fix added or rewrote holds against the code at HEAD.

Claims checked and found to hold:
- `NewFinalize`'s six own checks.
- `fabricengine.Open` and `Fabric.ReadParentTips` are exported.
- A nil `Queue` lands alone.
- No `seatengine` test uses `tmuxrec`.
- `ghrec` holds only the pull-request-edit recording.
- `prSessionWorld` runs over `tmuxrec`.
- `checkCosts` and `packageCostRow` pin both D8 facts.
- `latest.git_calls` is right, since `Counts` is embedded.
- The raise drops the cost baselines.
- `anchorstop.go` takes its choice from fabriccore.
- The `fabric-batten.md` stderr row exists.

Findings:

1. BLOCKING — D6's `landingshed` bullet ("`newLandingDeps` fills the seams `NewFinalize` requires…", "a seam left nil takes the path its nil case names") and D6's rationale ("`NewFinalize` requires `OpenFabric`, `OpenParentFabric`, `DescriptionPath`, `Lock.Store`, `Lock.Owner` and `ReadParentTips`").
   The list of required seams is incomplete, and the seam it leaves out is one D6 itself bars.
   Evidence: `NewFinalize` calls `newResolver(deps, …)` (`internal/landingshed/finalize.go:155`), which calls `mergeresolve.New` with `Shuttle: deps.Shuttle` (`internal/landingshed/deps.go:42-44`). `mergeresolve.New` refuses a nil `Shuttle`, an empty `WorktreeRoot`, an empty `ScratchDir` and an empty `StencilsDir` (`internal/mergeresolve/deps.go:126-136`).
   D6 also says "a new flow sets no stand-in in `Deps.Shuttle`". So the flow can be built only over the production `shuttleengine.Runner`, and nothing in the record says how a tier1 flow gets one. F1's reachability premise stays open for the one flow that remains.

2. MEDIUM — D3's `gitrepo` bullet: "such as the push error classifiers that `pushretry_test.go` holds, stays".
   `pushretry_test.go` holds only `retryablePushRefusal`: `TestRetryablePushRefusal_…` and `TestPushWithRetry_…` (`internal/gitrepo/pushretry_test.go:20`, `:93`).
   No `_test.go` in `internal/gitrepo` calls `mapPlainPushError`, `leasedPushError` or `lastLineHolding` (grep found none). They are pure but have no tier0 rows, so the "pure with tier0 rows stays" rule does not cover them. Yet they were dropped from D3's move list, which leaves them with no row. This claim came over from the review's F10.

3. LOW — D6's bullet ("only `loomcli`'s unexported `memberLandingDeps` fills `Deps.MemberDeps`") and its rationale ("which only `loomcli`'s unexported builder fills").
   This holds only for production code. `envkit.LandingDeps` also fills `MemberDeps`, with an error stub (`internal/testkit/envkit/envkit.go`, the `MemberDeps:` field of `LandingDeps`).

No throwaway repositories were created.

Tool calls:
- Listed `internal/seatengine`, read `anchorstop.go:133-160`, grepped the gitrepo tests for the classifiers and read `finalize.go:128-155`. My context had only an empty grep result for `seatengine`, and none of the rest.
- Read `deps.go:37-70` (`newResolver`) and the test names in `pushretry_test.go`, to see what `NewFinalize`'s resolver needs and what that file pins. My context lacked both.
- Grepped `mergeresolve.New`'s nil checks and the classifiers' callers. My context lacked the resolver's own requirements.
