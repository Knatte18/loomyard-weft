# Let a hard-cap grant open a round that is already past the cap

`lym loom circling continue` could refuse at the hard cap although the segment held an extra-round grant for that very round.
A grant raised the cap by exactly one, which is not enough when the granted round is already past the cap,
as a round reviewing an amendment can be.
The advertised extra round then could not run.

A grant now raises the cap to one past the later of the cap and the granted round, for every reader of the cap.
In the generation that granted it, the round after the granted one therefore runs.

Design decisions:

- A grant carried into a later generation still raises the cap by only one, because round numbers start afresh there.
- The grant record gains an optional `generation` field.
  A grant counts as carried when its generation differs from the run directory's,
  or when its escalation digest does not match the record at the granted round.
  The digest alone is not enough: a later generation can write a byte-identical escalation record.
- A grant or run directory without a generation is judged by the digest alone.
  This covers grants already on disk.
- The escalation facts decide whether a grant is carried by the same generation comparison as the cap.
- A malformed generation record is now an error when a grant is recorded or applied, instead of being ignored.
  A cap reader that cannot return the error warns and leaves the cap unraised.

To check by hand:

- The prose describing the grant must not promise a raise past the granted round for a carried grant.
  Check `docs/overview.md`, the `circling continue` help text, the doc of `BudgetRuling.MayContinue`,
  the `shedadapters` package doc, the header of `capgrant.go` and the doc of `Bouncer.atHardCap`.

## Merge danger

**Door:** two-way
**Blast radius:** `shedadapters`
