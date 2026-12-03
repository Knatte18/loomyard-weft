```yaml
lens: fix-affected-set
outcome: reported
```

Checked: F1 and F3 cover every site. No findings.

- **F1:** `extendDeadline` has three callers in `internal/shedarbiter/call.go`. Line 174 is the one the fix changed. Line 373 already passes `true`, and the definition is at line 220. The tackler twin in `internal/sheddriver/tackler.go:170` keeps `markerOwned` with no strand condition (line 165). Its only `WriteTacklerMarker` calls are at lines 299 and 376, both after the strand is known, so it never writes a strandless marker and needs no change.
- **F3:** `RemoveArbiterMarker` is called at `internal/shedarbiter/call.go:334`, `343` and `528`. The new `doc.go` text covers them: a failed start, a failed record whose strand was stopped, and `finish`. The two exits where the stop fails (`call.go:340`, `call.go:409`) leave the marker standing, as the text says. No other doc names when the arbiter marker is removed; `internal/loomcli/doc.go:156` and `internal/loomcli/circling.go:252` speak only of the hold standing before its deadline, which still holds.
- **F2:** a `decision`-class finding held by the parent, not checked.

Tool calls (2 of 6):
1. Grep for `extendDeadline(`, `RemoveArbiterMarker(` and marker doc phrases across `internal`, non-test files; my context held no caller list.
2. Grep for `WriteTacklerMarker` and `markerOwned` in `internal/sheddriver/tackler.go`, to see whether the tackler writes a strandless marker.

I created no throwaway repositories.
