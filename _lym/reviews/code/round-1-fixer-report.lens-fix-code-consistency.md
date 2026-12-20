```yaml
lens: fix-code-consistency
outcome: reported
```

Checked the fix change set for agreement with its siblings and the sets it had to cover.

Sets left unchecked: none. I reran the searches for F9 and F7, and checked F1, F2, F3 and F10 against searches already in context.

1. **LOW**: F9's header cleanup missed `internal/websterengine/gitfake_test.go:3-4`.
   - The header says "a test whose behavior is git itself builds a real scratch repository in a //go:build tier1 file instead."
   - The flows that test git behaviour (`bracketflow_test.go`, `resetflow_test.go`, `verifyflow_test.go`) build no scratch repository; they use `newWebRig`'s hub pair and select their tier with `tiergate.Require(t, 1)`.
   - The sentence is unchanged from the merge base, so the cut made it false without editing it.

2. **LOW**: F7's set has a second member, `internal/webstercli/fixverify_test.go:23`.
   - `TestWebsterCLI_PairSlug` (tier1) still builds its own hub with `hubforge.CopyHub` plus `hubforge.AddPair`, outside the rig.
   - F7's premise is that D4 allows no hub builder besides the rig, the kept tier2 and tier3 tests, the wrapper tests and the standing fakes. This test appears to be none of these.
   - The rig already holds a pair and a prime, which covers the three rows (with the slug `hubforge.TemplatePairSlug`).

3. **LOW**: the new `webRig.git` helper (`broadrig_test.go`) was applied to `bracketflow_test.go` and `broadrig_test.go` only.
   - `internal/websterengine/resetflow_test.go` still calls `gitkit.Git(t, r.root, …)` at lines 62, 64, 76, 122, 123, 168 and 219, on a `resetRun` that embeds `*webRig`.
   - The package now has two spellings of the same call.

I created no throwaway repositories.

Tool calls:
1. Grepped test headers and users of the shared fixtures; context had only part of the header grep.
2. Grepped hub builders in `webstercli` tests and raw rig git calls in `websterengine` tests; context held neither.
3. Read the head of `fixverify_test.go` and the merge-base header of `gitfake_test.go`; context held neither.
