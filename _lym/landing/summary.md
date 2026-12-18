# Match plan cards named without zero padding in the round check

The review round check exempts a plan card file from its changed-file rule
when an amending decision entry names the card.
It matched only the file's stem (`06-card-slug`) or the bare slug (`card-slug`),
so an entry that wrote `6-card-slug` did not count, and a finding on that card file was refused.
This affected cards 1 to 9.

`namedByAmendment` now also accepts the stem with its number's leading zeros dropped.
The match is still a whole token of at least 4 characters.

The package documentation states the three spellings, and a new test case covers the unpadded one.

## Merge danger

**Door:** two-way
**Blast radius:** burler
