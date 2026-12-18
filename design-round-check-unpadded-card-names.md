# The round check misses cards an amendment names without zero padding

`round-check-unpadded-card-names` · Task · bug, burler, parsers · starting · Worktree-Create

Depends on: [`circling-continue-ignores-grant`](design-circling-continue-ignores-grant.md)

## Seen

`namedByAmendment` in `internal/burlerengine/roundcheck.go` matches a card an amending decision entry names
by its zero-padded file stem (`06-…`) or its bare slug.
Run peer-service-pairing's entries, 2026-12-18, wrote cards 6 and 9 as `6-…` and `9-…`,
so the round check refused fixes to those card files: findings F25, F26, F28 and F29 stayed tied to the overview line instead.
It affects cards 1 to 9 in any run.

## Idea

Match a card number with or without its leading zero, so `6-slug` and `06-slug` name the same card.
