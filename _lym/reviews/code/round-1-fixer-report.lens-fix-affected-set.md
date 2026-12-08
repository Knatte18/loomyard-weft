```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun each set-premise finding's search (F2, F3, F4) and check the fix covers every member.

Unchecked findings: none. I checked F2, F3 and F4. F1 names a single site, so it is not a set.

- **F2:** no findings. A grep for `parentwait` and the parent-wait wording across `.go`, `.md` and `.yaml` files, `_lym` excluded, finds only unrelated `ParentWait` identifiers. Those are in `websterengine`, `driftengine` and `loomengine`. Both members the review named are removed, and no third reference remains.
- **F4:** no findings. Every row left in `TestFlow_PlaceCountsFromTheParentOrchWindow` either pins a flow-level behaviour or is a row the review asked to keep:
  - `NextStartsAfterTheOrchsDesktop`
  - `SameStartsOnTheOrchsDesktop`
  - `AnUnlistedSessionLeavesTheWindow`
  - `AnOrchWindowKWinDoesNotShowLeavesTheWindow`

  None of them duplicates a `TestOrchDesktop` row the fix missed.
- **F3:** one finding.
  - **LOW** — `internal/reedengine/attach_integration_test.go`, `assertAttached`. The fix covers one of the two unreached members the review named, `Engine.ClientPIDs`. The other, `sessionClientPIDs` at `internal/reedcli/placewindowchild.go:194`, is still reached by no test. A grep for `ClientPIDs|sessionClientPIDs` finds callers only at `placewindowchild.go:165` and `:207`.

    The review's premise was that "a wrong session target … would leave every task window unanchored". `sessionClientPIDs` is where that target is chosen: `lymcwd.NamedWorktree`, then `hubgeom.ReedGeometry(location)`, then `reedengine.New(...)`. The new test pins the `#{client_pid}` format and the exact-session target inside the engine. It does not pin which worktree's session the reedcli path picks.

    The fix as proposed covered only the engine, so this is a residual gap rather than a regression.

Throwaway repositories created: none.

Tool calls:
1. Grepped for the F2 and F3 search keys across the repository, because my context held only the review's named sites, not a repo-wide search.
2. Read `internal/reedcli/placewindowchild.go:190-209`, because my context lacked the body of `sessionClientPIDs`.
