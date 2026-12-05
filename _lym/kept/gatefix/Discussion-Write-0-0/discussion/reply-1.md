# Reply to report-1

Fixed both failures in `_lym/discussion/decision-record.md`; `lym loom validate-discussion` now returns `ok: true`.

- `decision-not-in-acceptance` (D4): the first acceptance criterion is now labelled `D1, D2, D4`.
  It adds that a row key naming a test command, counter or result format is an unknown key, so D4's tier keys stay out of the row.
  The existing unknown-key refusal already enforces this, so no new test and no new decision.
- `citation-path-missing` (line 187): `internal/langtable` is now `internal/langtable` (new) in the Review D10 criterion.

Left: nothing.
