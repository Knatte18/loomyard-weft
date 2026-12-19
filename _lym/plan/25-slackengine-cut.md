# Card 25 — slackengine-cut

**Custom:**
- `internal/slackengine#`
- `.scratch/test-cut-figures.md`

**After:**
- `1-boardengine-hold-judgement`
- `21-slackengine-folds`
- `22-slackengine-retry-rules`
- `23-slackengine-relay-rules`
- `24-slackengine-rig`

**Intent:** The one deletion card of `internal/slackengine`, as the parent's added decisions order.
The type is `Custom` because the members it deletes are named by the redundancy report at run time.

1. Run `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/slackengine -out .scratch/test-redundancy-test-cut-board-creel-slack.md`.
   The package holds no tier2 test, so the tags stop at tier1.
   The stderr line `redundancy: ./internal/slackengine (<n> tests)` and the report's candidate list are the evidence.
2. Delete every loop-test subtest and test the report lists as removable whose rule a table of cards 21 to 23 or a kept loop flow holds, one flow per loop staying (D5).
   `TestOutboundRead_KnockOffPostMentionsTheOperator` folds into `TestOutboundRead` as the flow's mention rows, its window cases being `TestOperatorMentionsDue`'s.
3. Delete the re-checks of creel's own values (D6): `TestInboundRead`'s `BodyOverCreelsCapIsAnsweredNotPosted` with its `AtTheCap` and `OverTheCap` rows,
   and the retention parts of `TestBridgeReceive`'s subtests at `bridgein_test.go:422` and `:806`, whose reaction `TestRetryRules` now holds, keeping each subtest's other assertions.
4. A case that broke before, or guards lost mail or corrupt records or run state, keeps a row (D6).
5. Delete the helpers and `export_test.go` members nothing uses afterwards.
6. Run the report again with the same command and confirm no kept test lost its only holder.
   When it shows a rule with no holder left, restore the deleted test or subtest, or add the rule as a row of a kept table or flow, before this card's commit, and run the report again.

Record under `## Rule map` in `.scratch/test-cut-figures.md` each deleted top-level test, subtest and table case, the loop tests' subtests among them, under the family whose row or flow holds its rule, and write those rule-map lines into this card's commit message body.
No production code changes.

**ImpactSummary:** Test-only over `internal/slackengine`: report-listed subtests and creel-value re-checks go, one flow per loop stays; production code stays as it is.
