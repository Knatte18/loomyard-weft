# Reply 1

Fixed, all in `_lym/plan`:

- `card-missing-field` for cards 5, 6, 7 and 10: added an `**ImpactSummary:**` line to each.
- `dependency-undeclared` for cards 3, 6, 7, 8 and 9: added an `**After:**` field before `**Intent:**`.
  - Card 3 lists `2-reed-record-pane-ops`.
  - Card 6 lists `2-reed-record-pane-ops`.
  - Card 7 lists `2-reed-record-pane-ops` and `6-strandbroker-rules`.
  - Card 8 lists `2-reed-record-pane-ops` and `3-shuttle-broker-entries`.
  - Card 9 lists `4-creel-broker-verbs`.

`lym loom validate-plan --lens-review` now answers `ok: true`.
The only findings left are the `create-new-unit` ones, which are informational.

Left: nothing.
I did not touch `lens-review.md`, and the validator reports no missing or incomplete lens review.
