```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or changes, find the test row that pins it.

**Per behaviour, the test that pins it**

1. `--tier0-base` without `--gate` is refused: `TestGateTest_RefusesBeforeResolvingTheHub`, the row "--tier0-base without --gate…" (`internal/gatecli/cli_test.go:81`).
2. `--tier0-base` beside `--diff` is refused: the same test, the row "--tier0-base beside --diff keeps one" (`cli_test.go:82`).
3. `--tier0-base` beside a key whose scope is not all is refused: `TestGateTest_Scopes` (`scopes_integration_test.go:475`, darn-write).
4. The detached runner gets the flag forwarded: `TestTestRequestWords_MainPackages`, the row "Tier0Base" (`detachfront_test.go:472`).
5. Under the go scoper, tier0 is narrowed to the impacted set of the diff from the revision, other tiers run whole, the guard step is planned, the derivation is named on stderr, and the run record has form `base`: `TestGateTest_Scopes`, the "--tier0-base runs tier0…" subtest (`scopes_integration_test.go:478-495`).
6. In `tier0BaseScope`, an inert-only diff gives tier0 an empty share: none.
7. In `tier0BaseScope`, a derivation that falls back (`targets.Whole`) runs every tier whole: none.
8. In `tier0BaseScope`, kept tiers that hold no tier0 (for example tier1 covering tier0) run every tier whole: none. The only row deletes tier1's `covers` to avoid this branch.
9. In `tier0BaseScope`, a scoper other than go runs every tier whole: none.
10. In `computeScope`, `allScope`'s inert check (empty scope over the merge base) takes precedence over `--tier0-base`: none.
11. In `tier0BaseScope`, a guard-scan error or derive error is refused: none. The refusal helpers are shared with the computed path, so this gap is minor.
12. Finalize picks `Tier0BaseCall(own, mergeInBase)` when the merge brought parent commits and the key has scope all: `TestFinalize_NarrowsTheGateToTheDiff`, the row "a merge that brought parent commits" (`verifygate_integration_test.go:80`).
13. With no fork point read, Finalize runs the call whole: the same test, the row "…with no fork point read" (line 81).
14. Under a key of scope diff, Finalize runs the call as it is: the same test, the row "…under a key of scope diff" (line 82).
15. After a failed narrowed gate, the fixer's re-run uses the key's own call: the same test, the row "a failed tier0-narrowed gate" (line 83).
16. `passedByAnotherCall` does not count a pass of own plus any added flag: the same test, the row "only the key's own passes", which now includes `tier0Narrowed` (line 76).
17. `mergeInBase` comes from `before.taskBase`. It is pinned only through a stubbed `deps.MergeBase` returning `"fork-1"` (`verifygate_integration_test.go:111-113`). The wiring is pinned. A real merge base after an earlier merge-in and the second-pass refresh after the parent moved again are not, but the value source is the existing `readMergeBefore`, so I raise no finding.

**Findings**

- **MEDIUM, design.** `internal/gatecli/scope.go:194-234` (`tier0BaseScope`) and `scope.go:174-178` (`computeScope`). No test covers the fallback branches the diff adds:
  - an inert-only diff giving tier0 an empty share;
  - a derivation that falls back to whole (`targets.Whole`);
  - kept tiers with no tier0 because a higher tier covers it;
  - a scoper other than go;
  - `allScope`'s inert-only empty scope taking precedence over `--tier0-base`.

  Evidence: the only `--tier0-base` scope row is `scopes_integration_test.go:478-495`. It deletes tier1's `covers` at line 482 to avoid one of these branches, and no other test names `tier0-base` (grep over `*_test.go`).

  Fix: add rows to that `TestGateTest_Scopes` subtest rather than new tests. Keep tier1's `covers` and want every tier whole. Change only inert paths since the revision and want no tier0 invocation plus the stderr "every changed file is inert" line. Use the scoper `none` and want every tier whole. Use a base that is not an ancestor and want the "falls back to whole" line with every tier whole.

Tool calls:
1. Grepped `*_test.go` for `tier0-base`/`Tier0Base` and the `wantArgs` helper, to confirm no other test reaches the new branches. My context held only the diff's own test hunks.
