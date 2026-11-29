```yaml
lens: fix-consistency
outcome: reported
```

Task: consistency check (fix-consistency lens) of the F1–F4 change set against its surroundings.

1. **LOW.** Changed text: the new rule that a failed digest lists only its own attempt's renames (`doc.go` "Digest persistence", `summary.md` Design decisions, `failBatchInput.Renames`). A sibling comment was left stating the wider claim.
   - Summary: the `EarlierRenames` comment still says a recovery's "terminal digest lists them beside its own".
   - Evidence: `internal/runplan/state.go:171` reads "A recovery carries them onto its fresh record, and its terminal digest lists them beside its own."
   - A failed recovery's digest is terminal. `failBatch` sets `Renames: in.Renames`, which holds only that attempt's renames, or none, and never `EarlierRenames`.
   - `doc.go` was narrowed to "done, stuck or dead" for this reason; this twin was not.

2. **LOW.** Changed text: `_lym/landing/summary.md`, the rewritten Design decisions bullet. The "What changes" bullet it depends on was left as it was.
   - Summary: "What changes" still says without qualification that "`PersistRecoveryTerminal` lists those renames on the terminal digest ahead of the recovery's own."
   - Evidence: `PersistRecoveryTerminal` also writes failed terminal digests through `failBatch` (the suspect, card-not-done and amendment branches). Those do not list the earlier renames, as the Design decisions bullet itself now says ("A failed digest lists the renames its own attempt's pass applied").

Nothing else disagrees in what I checked: template lines 70–73 and 132, `render.go` skipping failed digests, the `recordedRenames` comment and the test header comments.

Tool calls made: none.
