```yaml
lens: fix-consistency
outcome: reported
```

fix-consistency lens: checking that the round-2 changes agree with the sibling decisions, criteria and cross-references they touch.

- **MEDIUM**: D4's rewritten builder sentences dropped the round-1 guarantee for the rest of the smoke helper file.
  - Changed text: in D4, the fix deleted "The helpers of `internal/creelcli/smoke_helpers_test.go` that the tier3 `internal/creelcli/smoke_llm_test.go` uses stay unchanged." and put in its place a list of builders that stay, which names only `newSmokeHub`.
  - Problem: the other helpers in that file are no longer protected. These are the `smokeHub` methods `addStrand`, `addProviderStrand`, `startDaemon`, `creel`, `lastPane` and `awaitPane` (`internal/creelcli/smoke_helpers_test.go:93-159`), and both smoke tiers use them.
  - Why it matters: under D6's "helpers … nothing uses afterwards" rule, a coder who cannot run tier3 could change or drop them. Round 1's F7 resolution relied on the deleted sentence, and the review's prior answer to F7 says "D4 now keeps the smoke helpers unchanged". The fix therefore dropped a sibling guarantee instead of narrowing the "two rigs" wording.
  - Evidence: the file header says it "builds what both smoke tiers share" (`smoke_helpers_test.go:9`).
- **LOW**: D5's placement list says "the steps built on `orchRig`", but `orchRig` (`cli_test.go:1970`) is a hub-building closure over `newRig`.
  - D4 now removes `newRig` and says each flow calls `internal/hubforge` itself. Neither D4's list of builders that go nor its list of builders that stay names `orchRig`.
  - A reader cannot tell whether `orchRig` goes with `newRig` or stays as a hub-building helper inside `TestCreelCLI`.

Calls made:
- I listed the `func` declarations in `smoke_helpers_test.go` and read its header. My context held only line 49 (`newSmokeHub`), so I needed this to see which helpers the reworded D4 no longer covers.

No throwaway repositories created.
