Fixed `TestBurlerFixProducer_Call_GateFailedAndChangedReviewArchiveTheWholeRound`, row "a terminal budget stop behind a note on a parent merge names the stop and its way forward and keeps the round" (commit acb20267b).
The fixture added a space after `verifytree.BudgetStopLead`, which already ends in one, while the halt reason collapses runs of whitespace.
The assertion is unchanged apart from that doubled space.

`lym gate test ./internal/shedadapters` and `lym gate test --gate darn-write` both pass.
Nothing is left unfixed.
