```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1, F2 and F4 changes through the fix-proposal lens.

**F4 (`HubOfClaudeAccountsDir`, `hubpaths.go`, `forecast.go`): no findings.**
- `ClaudeAccountsDir(hub)` is `hub/&lt;Bolt&gt;/.lym/claude`, so three `filepath.Dir` steps return `hub`.
- The empty guard is needed, because `filepath.Dir("")` returns `.`.
- `hubName("")` returns `""`, so `hubNameOfAccountDir` keeps its old results.
- `filepath` is still used in `forecast.go` by `hubName`.
- The gate compiled and passed, so there is no import cycle.

**F2 (`**Door:** one-way`, `_lym/landing/summary.md`) — LOW:** the first `## Design decisions` bullet is now stale.
- It still says "No reinterpretation ships: `claude.pacing.fallback_cap` keeps its meaning as a count".
- The review's F2 premise is that the cap no longer holds below `fallback_from`, so a machine that set the cap now gets a different limit from the same value.
- A reader sees one-way under Merge danger and a "no reinterpretation" claim two sections up.
- Reword that bullet to say the cap now holds only at or above `fallback_from`, and that setting `fallback_from` to 0 restores the old hold on a live reading.

**F1 (refusal wording, `_lym/landing/summary.md`) — LOW:** one new claim is unverified.
- The example text matches `forecast_test.go:224`, so the example is right.
- The new rationale, "The ledger records no worktree for a launch, so a launch cannot be named by one", comes from the review.
- `activeLaunch` (`sessionledger.go:105-108`) holds only `Kind` and `Model`, so the no-worktree part holds.
- It also holds no hub, yet the refusal names launches by hub, as `forecast_test.go:220` shows (`build in models`).
- I did not find where `activePlaces` gets the hub, so the summary's "by kind and hub" for launches is unconfirmed.
- Confirm where `activePlaces` is built, and state the rationale as the source actually gives it.

Calls made:
1. `grep -n "type activeLaunch" -A12 internal/shuttleengine/claudeengine/*.go`: my context lacked the struct's fields, and I needed them to check the ledger claim.
