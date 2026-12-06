# Reply to report-1

## Fixed

- `card-missing-field/5-orchroute-run-post-rule`: added the `ImpactSummary:` field to card 5.
- `card-missing-field/9-autonomy-module`: added the `ImpactSummary:` field to card 9.
- `doc-go-unlisted/6-run-post-reroute-callers`: listed `doc.go` of `internal/burlercli`, `internal/loomcli`, `internal/webstercli`, `internal/reedcli` and `internal/adoptcli` under card 6's Uses.
  The card changes callers only, so those docs stay as they are, and no later card targets those packages.

## Left

- The `create-new-unit` findings are informational and name intended new units, so nothing to fix.
- The lens review record `_lym/plan/lens-review.md` was not touched. It looked present, and I did not judge its completeness.

`lym loom validate-plan --lens-review` now returns `ok: true` with informational findings only.
