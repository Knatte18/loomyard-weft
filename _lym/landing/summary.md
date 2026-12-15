# Charge no branch for overview growth a parent merge brought in

Two branches can each keep `PATTERN.md` under its headroom line and still pass the line together once one merges the other.
The headroom lint measured the merged overview against the merge base alone,
so it charged the parent's growth to the branch and refused it.
With a 15393-byte base, a 15561-byte branch and a 15563-byte parent merge to 15731 bytes,
past the 15564-byte line and well under the 16384-byte cap.
The card gate's `pattern` lint step compared only with HEAD, so it passed on the same commits.

## What changes

- `patternlint` finds the branch's latest merge of its parent and reads the size that merge left the overview at.
  `pattern.Headroom` takes that size as the branch's limit, up to the hard cap.
  Growth after the merge is still a finding, and so are the bytes the branch was over its limit before the merge.
- The gate's `pattern` lint step measures from the merge base the verify gate uses, as its `comments` step already did.
  Its finding names the `lint-pattern --base` call that checks a fix.
  With no parent, outside a hub or with an unreadable merge base it still measures from HEAD.
- `lint-pattern --base` reads the working tree instead of HEAD, so a cut can be checked before it is committed.
  The verify gate refuses a dirty tree before it lints, so it still judges the committed overview.
- The plan gate's `pattern-headroom` and `pattern-card-headroom` checks use the same limit.
  Without that, every plan written after such a merge would be refused.

## Design decisions

- A merge counts as one of the parent when the base commit holds the commit it merged.
  A merge of any other branch stays the branch's own growth.
- Text added while resolving a merge is read as the merge's, so it is limited by the hard cap alone.
- `pattern-card-headroom` measures each card from the branch's base instead of from the card before it,
  since that is now what the card's lint step does.
  It flags only a card that grows the overview.

## Tests

`TestLintVerbs_OverPlainRepositories` merges a parent into a branch in real repositories.
Its cases are one merge, a second merge, growth after a merge, growth past the line before one, and a merge past the hard cap.
The gate's scope flow test checks that the `pattern` step reads committed growth from the merge base and names that base.

## Merge danger

**Door:** two-way
**Blast radius:** gate
