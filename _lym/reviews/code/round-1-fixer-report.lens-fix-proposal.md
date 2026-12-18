```yaml
lens: fix-proposal
outcome: reported
```

**Finding 1 — MEDIUM — `internal/gatecli/scope.go` (`goPackagesScope`, the `sc = withChangedTests(...)` line, now also reached when `fold.Whole`)**
- **Summary:** a scope-own call that falls back to whole, or widens to whole, now reads its changes, and the guard scan then drops watched guard tests.
- **Evidence:** the whole scope previously returned with `changesRead` false. `scanGuards` (`guardscan.go:212`) passes `sc.changesRead` to `dropUnconcernedWatched`, which deletes every watched guard test that `sc.changed` leaves alone.
- **Case:** a change to `nested/n.go` makes the derivation fall back to whole, because the file is "neither a Markdown file nor under a Go package directory". Every guard test of the module should then run. Because `changesRead` is now true, a guard test whose `//lym:watch` patterns match none of the changed files is dropped.
- **Why it matters:** the fallback exists because the derivation cannot say what the change reaches, so skipping watched guards there reverses its intent.
- **Unverified:** I did not read whether `scanGuards` runs on a `whole` scope, so the case depends on that.
- **Fix to consider:** read the changes for the unrun naming without letting `scanGuards` use them on a whole scope.

**Finding 2 — LOW — `internal/gatecli/scopes_integration_test.go`, own-key step**
- **Summary:** the new coverage drives only the explicit-targets arrival.
- **Evidence:** the changed paths of the high-risk, whole and green-narrowed arrivals in `goPackagesScope` have no assertion. Under the test-economy rule, a missing test for a single case is not a finding unless it broke before or guards something critical. This is a note, not a request.

**F2:** I found no breakage. The `FillsTheUnrunTestsNote` subtest asserts an exact literal, and the fixer's red-check showed it failing with the read removed.

Further tool calls (1 of 6):
1. Read `internal/gatecli/guardscan.go` lines 190–245. My context held only the grep hits for `dropUnconcernedWatched`, not the function bodies.

No throwaway repositories created.
