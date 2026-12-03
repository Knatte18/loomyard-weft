```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code changed by the F1 and F2 fixes (fix-code-correctness lens).

no findings

Both commits change only package doc comments, so no function, branch, signature or test changed. I checked the new sentences against the code already in context:

- **F1, `internal/shedarbiter/doc.go`:** `writeMarker` logs attempt, strand, deadline and why, and `removeMarker` logs why. Each logs only after the operation succeeds. The earlier search showed no other non-test write or removal of the arbiter marker outside these two helpers.
- **F2, `internal/battencli/cli.go`:** `arbiterInFlightFrom` returns `Alive: true` for a marker with no strand without reading the directory. `arbiterHolds` bounds the hold at the deadline plus `noticeReportWait`, so "its deadline still bounds the hold" is true. Changing "Its" to "The row's" keeps the referent of the strand-revive sentence correct.

Tool calls made: none.
