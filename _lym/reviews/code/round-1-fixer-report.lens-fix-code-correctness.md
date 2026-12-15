```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix-code-correctness lens on the F2 change to `mergedBytes`, and on the F4 row removal.

No findings.

I ran the new `own`/`excess` arithmetic by hand, with `H` as the headroom line and a fork point 200 under it:

- **Branch +250, parent +150, clean merge:**
  - Sizes: `before = H+50`, `atParent = H-50`, `after = H+200`.
  - `own = min(H+50, (H-200)+(H+200)-(H-50)) = H+50`, so `excess = 50`.
  - It returns `H+200-50 = H+150`, so the lint says "cut 50 bytes", which is what the retained row `GrowthPastTheLineBeforeTheMergeStaysTheBranchsOwn` expects.
- **Branch +150, parent +150:**
  - Sizes: `before = H-50`, `after = H+100`.
  - `own = H-50`, `excess = 0`, and the limit is `H+100`.
  - This matches the passing rows `EachSideUnderTheLinePasses` and `ASecondMergePasses`.
- **The reviewer's case, where the resolution cuts the branch's 50 excess bytes:**
  - `after = H+150`, so `own = min(H+50, H) = H` and `excess = 0`.
  - The limit is `H+150`, and the lint no longer asks for bytes that are already cut.
- **Parent shrinks the overview, `atParent < atFork`:** `own` rises above `before`, `min` picks `before`, and the result is the old behaviour.
- **Failure of the new `readOverview(worktree, merge.parentTip)` call:** it returns the error unwrapped, like its neighbours. The recursive call and the signatures of `mergedBytes`, `BaseAt` and `Lint` are unchanged, so every caller holds.
- **F4 row removal:** `pattern` is still used by `lintTwoSidedOverview` in `internal/loomcli/lintfamily_integration_test.go`, so the import stays valid. The `TestHeadroom` row `a merge left it past the hard cap` still asserts the clamp with an exact finding, which fails if the clamp goes. I did not break the clamp to confirm that.

One thing is not a finding. No retained row exercises the new `min` path, where a resolution cuts the branch's excess. The review asked for no new row, and the old formula for that case gives a wrong limit but does not corrupt data.

No throwaway repository was created.

Further tool calls: none. My context already held every changed file and the review.
