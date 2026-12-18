---
round: 1
focus:
  - "internal/burlerengine/roundcheck.go namedByAmendment: does the unpadded name behave correctly for stems whose number is all zeros (e.g. `00-slug`) or has no zeros (`14-slug`), and does the minAmendmentStemLength check still apply to the new name as it does to the others?"
  - "internal/burlerengine/roundcheck.go namedByAmendment: can the unpadded spelling (e.g. `6-slug`) wrongly match a different card, such as `16-slug`, through the whole-token boundary rule?"
  - "internal/burlerengine/roundcheck_test.go: does the new case fail without the code change, and do the existing refusal cases (longer slug, other card) still check what they say?"
  - "Doc comment on namedByAmendment: does it describe the three spellings accurately against the code, and follow the repository's comment conventions?"
---

Small change: one function and one test case. Review focuses on edge cases of the number trimming and on token-boundary false matches.
