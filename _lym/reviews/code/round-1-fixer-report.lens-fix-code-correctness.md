```yaml
lens: fix-code-correctness
outcome: reported
```

Findings for fix-code-correctness:

**LOW** — `placeText(held.Kind, held.Hub, held.Worktree)` in `forecastAccount` (`forecast.go`)
- **Summary:** The running and reserved places may name the same hub differently.
- **Evidence:**
  - A running entry's `Hub` is "the path of the hub the launch runs in" (`sessionledger.go:60`).
  - A reservation's `Hub` is `c.worktree.AccountDir` (`accountreserve.go:122`), documented as "the hub's machine-local directory for an engine's account file" (`worktree.go:25`).
  - If the last path element of `AccountDir` differs from the hub path's, the same hub reads as `models` in one group and something else in the other.
- **Not established:** The call site that sets `call.Hub` (`accountverbs.go:411`) and the shape of `AccountDir`.
- **Why LOW:** The review's fix itself prescribed the base name of both fields, and no test mixes the two.

Everything else holds:
- **Predicates:** `activeOn` and `openOn` are the exact predicates the old inline filters used, so `len(f.active)` and `len(activePlaces)` stay equal and the "N sessions" count matches the list.
- **Hub-less launch:** A launch with an empty `Hub` renders by kind alone, and an empty kind renders as `unnamed`.
- **Callers:** `kindCounts` and `kindCountsText` are still used by `accountverbs.go`. `placesText` returns `none` for an empty list.
- **NaN:** The `!(x >= 0 && x <= 100)` check refuses NaN, and `%g` prints `NaN`, so the message reads "is NaN, outside 0 to 100".
- **Red-checks:** Both changed tests fail with their defect restored (the NaN row at `config_test.go:265`, the two refusal rows at `forecast_test.go:264`).

Calls made:
1. Grepped `Hub:` assignments in `claudeengine/*.go`, to see where the ledger's and the reservation's `Hub` come from; my context lacked it.
2. Grepped `hub` in `launchroom.go` and `AccountDir` in `shuttleengine/*.go`, to see what `AccountDir` is; my context lacked it.

No throwaway repositories created.
