---
round: 2
focus:
  - "In internal/planparser/renumber.go, numberListPattern and rewriteCardMentions: for every way a card reference can join numbers (slash, `, &`, `and/or`, `..`, `thru`, `up to` and the like), is the whole reference either rewritten or left whole and listed in prose_mentions, never partly rewritten in silence?"
  - "In internal/planparser/renumber.go (the reference pattern and mentionNumberRe) and internal/planparser/cardorder.go (mentionedCardSpans, read by undeclaredDependencyFindings): can a count after a singular `card N to` or `card N through` (`Split card 5 to 3 files`, `Extends card 1 to 3 more packages`) be rewritten as a card or raise a dependency finding, and does the handling of real ranges and of `card 5 or 6` still hold?"
  - "In internal/planparser/tablecells.go, cellReferences: is every changed card number in a table cell rewritten or reported, including a lone number under a header without the word card, and do contracts/specs/loom-plan-spec.md, the help texts in internal/loomcli/renumber.go and _lym/landing/summary.md say what the code does?"
  - "In internal/planparser/tablecells.go and renumberReferences in internal/planparser/renumber.go: are tables and wrapped references behind a list or blockquote marker, numbers in underscore emphasis, card column header variants and bare references in Card Index intent text each rewritten or reported correctly?"
---
