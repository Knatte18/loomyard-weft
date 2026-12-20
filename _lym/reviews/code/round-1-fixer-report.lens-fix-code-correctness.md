```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code changed for F1, F3, F4 and F5.

No findings.

- **F1, new flow step:** the appended `echo more >> docs/note.md` leaves the tree dirty with HEAD unmoved. With the dirty check broken (`len(dirty) < 0`), the parent's red run failed at this step. With the check restored, the flow passed.
- **F3:** `end.shortage != ""` asserts what `end.shortage != tt.wantShortage` did when no row set the field. The package's tier1 run compiled and passed with the field gone.
- **F4:** the new comments match the loop at `internal/gatecli/counters_test.go:520-525`, which starts an invocation, writes `opening`, then calls `boundary`.
- **F5:** `iota` gives the same values and types as before: 0–1 for `ProjectSpread` and 0–3 for `FilteredShare`.

Tool calls: one grep of `internal/gatecli/counters_test.go` for how the test loop uses `opening` and `boundary`, because my context held only the struct and the first row.
