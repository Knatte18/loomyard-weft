verdict: fixed

## Parent changes

## Fixes

- `90670ae5a` fixes `TestOverview_RealFilePassesCheck` in `internal/pattern`: the `PATTERN-run-records` entry in `PATTERN.md` had grown to 284 characters of rule text, over the 280 cap, when "row gate fixer records" was added; dropping two articles ("the landing record and the index row" becomes "landing record and index row") brings it to 276, and the test passes in tier 2.
