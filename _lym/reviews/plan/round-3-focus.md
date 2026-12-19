---
round: 3
focus:
  - "Card 15 (`_lym/plan/15-planparser-findings-table.md`), its row rule and what each row asserts: read `internal/planparser/validate_test.go` whole and settle whether every assertion other than a finding count and card name has a stated destination. Sites to include: the 'a reparsed plan keeps the scope' subtest of `TestValidate_PartScope` (lines 2816-2834, over the Part assignment at `internal/planparser/overlay.go:97`), and the assertions on way-forward wording in a finding's Detail (for example lines 2023, 2145 and 2386), read against what decision D5 of the decision record says about a way forward that Go names."
  - "Every card that folds tests into a table or a flow: does its rule for what is kept carry over the assertions on refusal wording and on state passed through, as well as counts and outcomes, of the tests it deletes? Check each against the deleted test code."
---
