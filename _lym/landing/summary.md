# Match a plan card named without its number's zero padding

The review round check exempts a plan card file from its changed-file rule when an amending decision entry names that card.
It matched a card only by its zero-padded file stem, such as `06-card-slug`, or by its bare slug.
An entry that wrote `6-card-slug` did not match `_lym/plan/06-card-slug.md`,
so findings on that card were refused for cards 1 to 9.

`namedByAmendment` in `internal/burlerengine/roundcheck.go` now also tries the stem with the leading zeros of its number dropped,
so `6-card-slug` and `06-card-slug` name the same card.
The match is still a whole token, so `6-card-slug` does not match inside `16-card-slug`.
Card files are always written zero-padded, so only the unpadded spelling of a padded file needed adding.

`TestCheckReviewRound` gains a row where an entry names `6-card-slug` and a new BLOCKING finding sits on `_lym/plan/06-card-slug.md`.

## Merge danger

**Door:** two-way
**Blast radius:** burlerengine
