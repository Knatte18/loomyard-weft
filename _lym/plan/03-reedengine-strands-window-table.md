# Card 3 — reedengine-strands-window-table

**Create:**
- `plan:internal/reedengine#TestStrandsWindowChoice` -> `func TestStrandsWindowChoice(t *testing.T)`

**Edit:**
- `internal/reedengine#TmuxCmd.shellWindow`

**Uses:**
- `internal/reedengine#shellWindowOf`
- `internal/reedengine#markedStrandsWindow`
- `internal/reedengine#TmuxCmd.strandWindowTarget`
- `internal/reedengine/doc.go`

**After:**
- `1-reedengine-verb-family-call-tests`

**Intent:**
D2's strand-window target choice in `internal/reedengine/windowtarget.go` splits into staged pure functions, one per read (D2's staging rule).
Stage one is `shellWindowOf` in `internal/reedengine/selvagepane.go`, pure already, which `ensureShellWindowLocked` uses for the same lookup:
the window of the recorded Selvage pane, when the session's pane listing carries it.
`recordedPaneIDs` returns at most that one id (`selvagepane.go:235-240`), so `TmuxCmd.shellWindow`'s loop over it decides the same, and one function holds the rule.
Stage two is `markedStrandsWindow`, which is pure already.
`TmuxCmd.shellWindow` keeps both reads and their order, `list-panes -s` only when `recordedPaneIDs` is not empty and then the strands-marker `list-windows` only when stage one finds nothing,
and asks `shellWindowOf(st, windowByPane)` in place of its loop.
`TmuxCmd.strandWindowTarget`'s fallback to the session's current window stays as it is.
Card 1's `TestWindowVerbs_TmuxCalls` window-target subtest pins the two reads in order and passes unchanged.

`TestStrandsWindowChoice` (tier0, `t.Parallel`) is one table per stage.
`shellWindowOf` rows over built `ReedState` values: a recorded Selvage pane the listing carries gives its window;
a recorded id the listing lacks, as a stale id naming another session's pane, finds nothing;
a nil state and a state with no Selvage pane find nothing.
`markedStrandsWindow` rows: the first line marked 1 wins; no marked line finds nothing;
a line of the wrong field count is skipped; an empty listing finds nothing.
Expected values are literals.
The plan tier0 budget: it adds about 0.05 seconds to one tier0 run.

**ImpactSummary:** one method of `windowtarget.go` delegates its pane-to-window lookup to the existing pure `shellWindowOf`; reads, order and callers are unchanged.

**Commit:** 3: reedengine: choose the strands' window in staged pure functions with a table
