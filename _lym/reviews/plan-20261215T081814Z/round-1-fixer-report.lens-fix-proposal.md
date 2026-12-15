```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer applied as proposed (F1, F3–F8), using the plan as changed.

**Findings**

1. **LOW** — card 5, new `refuseLayout` sentence ("It takes the server's dev directory…").
   - `refuseLayout(w, hub)` is a free function with no server access (`internal/hubview/pages.go:232`).
   - It is called from `pages.go:271` and `pages.go:363`, which are `serveLayout` and `serveStylesheet`.
   - Giving it the dev directory changes both callers. Card 5's **Edit:** list names `refuseLayout` and `Server.serveAuth` but neither caller.
   - The `ImpactSummary` ("`WriteLauncher` has two callers…") also never mentions that `refuseLayout` gains a parameter and two callers change.
   - Fix: add the two callers to the **Edit:** list, or say that `refuseLayout` becomes a `Server` method.

2. **LOW** — card 11, "A slug of `CostOptions.Live` whose archive tag is in the window is left out of `Live`".
   - Card 12's `cost-live` draws one bar per run in `Live`.
   - A run in `Landing` or `Cancelling` that already has its tag therefore vanishes from `cost-live`, while `HubRun.LiveSession` can still be true (its sessions still live).
   - Card 12 says nothing about this. Card 11's **After:**, the reviewer's own "Unverified: that no panel wants the run in both lists", and card 12's dot semantics all leave it open.
   - Fix: state in card 12 that `cost-live` omits such a run, or keep it in `Live` and drop only the `Runs` side.

3. **LOW** — card 11, "A live run with no branch, usage directory or run record has a `RunCost` with no `Rows`".
   - Card 10 says such a run "stays a live run at zero known cost", and card 11 defines `CostUSD` as nil when a run "has none" of its sessions.
   - A reader can't tell from the text whether `CostUSD` is nil or zero for this run.
   - Fix: say that `KnownUSD` is 0 and `CostUSD` is nil, or that it is 0.

No findings on F1, F3, F7 or F8. F4's wording matches the card 11 addition apart from the nil/zero point in finding 3.

**Calls**
- One `grep` of `refuseLayout` and `devDir` in `internal/hubview/*.go`: card 5's changed text doesn't show `refuseLayout`'s signature or its callers.

No throwaway repository created.
