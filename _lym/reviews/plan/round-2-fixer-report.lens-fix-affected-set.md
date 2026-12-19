```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix for F11 and F12 covers every member of the sets their premises rest on.

Unchecked findings: none. I reran the search for both F11 and F12.

**LOW: card 28 `TestDecideRedFirstRun` rows and card 30's unchanged statement that the per-label, record and exit-code cases are now rows.** The hold's own way forward to the writer is left with no content assertion.
- `redfirstgate_test.go:18`, the exit-4 row, asserts `wantSend`: "add and commit a test that fails on the merge base…" and `under a title opening "No test seam"`. Those strings come from `redFirstHoldLine`, not from `redFirstFailure`.
- The new hold row asserts only the title in `redFirstFailure`'s findings.
- The other hold tests (`:349`, and `:310` for `Final`) assert only `Send != ""` or the findings.
- Card 30's code-beside-prose case takes the assertions of a row that has no `wantSend`.
- So a `redFirstHoldLine` that drops the way forward would pass every kept test.
- A possible fix is for the hold row to also assert that `redFirstHoldLine(res)` names `No test seam`.

**F12:** no findings. The three row kinds the card names (first attempt, later attempt, resume probe) match the mismatch tests in `burlerreview_test.go` (lines 856, 862 and 1036).

Outside my lens's terminal and way-forward set: the deleted test's labels-read-error and record-read-error rows (`wantErr`) appear in neither card 28's tables nor card 30's git cases. The round's fix did not change that.

Tool calls (no throwaway repositories created):
1. Searched `internal` and `cmd` for red-first callers and read `redfirstgate_test.go` from line 330; my context held only the first test.
2. Searched the test files for `ErrClusterForksMissing`; my context did not show the `burlerreview_test.go` rows.
