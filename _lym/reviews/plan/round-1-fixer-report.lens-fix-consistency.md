```yaml
lens: fix-consistency
outcome: reported
```

Task: check the round's change set for consistency with sibling cards and cross-references.

**Findings**

1. LOW — card 5, the new `refuseLayout` dev-directory sentence.
   - The sentence says `refuseLayout` now takes the server's dev directory.
   - `refuseLayout` is a plain function, `func refuseLayout(w http.ResponseWriter, hub Hub)` at `internal/hubview/pages.go:232`.
   - Its two call sites are at `pages.go:271` and `pages.go:363`, in `serveLayout` and `serveStylesheet`.
   - Card 5's **Edit:** list names `internal/hubview#refuseLayout` and `Server.serveAuth`, but neither caller.
   - Those two callers must change to pass the dev directory, and nothing in the card says so.
   - Card 5's ImpactSummary names only `WriteLauncher`'s callers.
   - The fix is to add `internal/hubview#Server.serveLayout` and `internal/hubview#Server.serveStylesheet` to the **Edit:** list. I did not check whether they are methods or plain functions.
   - The same list should cover the tests that drive the dev-mode wording, or the Intent should say that none is added.

2. LOW — card 11, `Live`'s definition against the new exclusion sentence.
   - Line 33 still defines `Live` as "those of `CostOptions.Live`", and the new sentence then removes the ones that already have a tag.
   - The two lines agree only when read together.
   - Rewrite line 33 to "those of `CostOptions.Live` that have no tag in the window".
   - A live run with no record is also described two ways.
     - Card 10 says it "stays a live run at zero known cost".
     - Card 11 says its `CostUSD` is nil "when any session's cost is unknown or it has none".
     - So it has `KnownUSD` 0 and `CostUSD` nil.
     - State the pair once in card 11 so `cost-live` can show it.

3. LOW — card 11 test sentence.
   - "a live slug that also has a tag" does not say whether that slug is one of the two landed runs or a third run.
   - Say which, so the test row can be written without guessing.

Card 2's **Move:** group agrees with its Intent and with card 6's **Move:** group. Cards 6, 10 and 12 are consistent with their siblings.

**Further tool calls**
1. `grep -rn "refuseLayout" internal --include=*.go` in the worktree. My context did not hold `refuseLayout`'s signature or its callers.

No throwaway repositories were created.
