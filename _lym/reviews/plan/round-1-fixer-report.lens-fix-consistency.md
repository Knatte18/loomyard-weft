```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the change set against its sibling cards and cross-references.

**MEDIUM: card 31, the replaced marker sentence (`_lym/plan/31-burlerengine-records-table.md`)**
- The new text says the settle rows "derive the copy's path from `ParentCopyPath`, as the settle test does".
- The same card's Intent, unchanged, says each row asserts "the records it leaves and its refusal, from literals:", and the settle moves are in that list.
- A coder cannot follow both without an exception. Either the card's "from literals" sentence names the copy path as the one derived value, or the rows use a literal path and the keep reason on `TestParentCopyPath` changes to match.

I found no other disagreement in cards 00, 07, 08, 12, 15, 19, 21, 27 and 28. The overview's Card Index and the tier0 budget still agree with the edited cards.

No further tool calls made.
