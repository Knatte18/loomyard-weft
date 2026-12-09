verdict: fixed

## Parent changes

## Fixes

- 06d1ceafc — `TestOverview_RealFilePassesCheck` failed because the `PATTERN-pair-remote` rule text in `PATTERN.md` ran to 318 characters, over the 280 cap. The commit rewords the entry to 274 characters and keeps every rule, the hub-round push per repository included. The `internal/pattern` tier2 run passes, 70 of 70.
