# Forking the landing-queue batches 09 and 11

The batch 09 implementer reports a possible design hole in cards 9 and 10, read from the code and reproduced by no test.
A run with a fixer change over the caps halts at the fix review limit and keeps no queue outcome.
Resumed while other runs wait, it may lead or join a batch under the cards' rules,
which would land the change with neither the fix review nor the operator's acceptance.
Neither card checks the fixer attempt record, so the plan is underspecified here and no batch fixed it.

The same report names `TestStore_Entries` in `internal/landingqueue/queue_test.go` as lacking `tiergate.Require`,
left from batch 01: `TestTierTags_OneTierPerTestFile` fails, and the batch gate skips that guard.
It also says `Finalize.Call`'s doc comment still states that any other run lands alone, which batch 09 made out of date.
