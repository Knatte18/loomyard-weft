```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the Goal points in the decision record.

**Decisions** (the answer key is the decision record alone; it has no `Added after Discussion` entries):
- G1: "Render the repeat count and last time on a folded history row of the halt note." (`_lym/discussion/decision-record.md:25`)

**Per change:**
- C1, `internal/haltnote/haltnote.go`: `Row` gains `Repeats` and `LastAt`. `Render` writes `repeats <N>, last at <time>` when `Repeats > 0`. The new constants `repeatsPrefix` and `lastAtInfix` and the doc comments come with it. Traces to G1.
- C2, `internal/haltnote/haltnote.go` `parseRow`: it changes from a four-part split to reading each field after the third by its prefix. This is forced by C1. The package's contract is that Parse reads back what Render writes (`internal/haltnote/doc.go`, and the round trip in `TestRenderParse`, `haltnote_test.go:88-94`). Without C2, the old parser would put the fold field into `RoutedTo`.
- C3, `internal/loomcli/halt.go:80` `writeHaltNote`: copies `Repeats` and `LastAt` from each `HistoryEntry` into the row. Traces to G1, since this is the site that fills the halt note's rows.
- C4, the tests: a new row in `haltnote_test.go:61-76` and a new case in `halt_test.go:183-192`. Both are forced by C1, C2 and C3.

**Per decision:**
- G1: built by C1 and C3, with C2 and C4 forced by them.

**Findings:** none.
- No change goes beyond G1.
- G1 is built in full.
- The crash-resume note, which `writeHistoryRows` writes (`internal/loomcli/entryobservation.go:182`), is a different friction note. G1 names only the halt note, so leaving that writer alone is no scope gap.
- No commit carries a `Pattern-Departure:` trailer, and none is needed.

Tool calls: none. I created no throwaway repositories.
