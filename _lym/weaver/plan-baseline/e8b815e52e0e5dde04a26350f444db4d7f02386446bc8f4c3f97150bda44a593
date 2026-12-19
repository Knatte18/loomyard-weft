# Card 24 — slackengine-cut

**Custom:**
- `internal/slackengine#`
- `.scratch/test-cut-figures.md`

**After:**
- `1-boardengine-hold-judgement`
- `20-slackengine-folds`
- `21-slackengine-retry-rules`
- `22-slackengine-relay-rules`
- `23-slackengine-rig`

**Intent:** The one deletion card of `internal/slackengine`, as the parent's added decisions order.
The type is `Custom` because the tests it deletes are named by the redundancy report at run time, and its subtests by the rows that hold them.

1. Run `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/slackengine -out .scratch/test-redundancy-test-cut-board-creel-slack.md`.
   The package holds no tier2 test, so the tags stop at tier1.
   The stderr line `redundancy: ./internal/slackengine (<n> tests)` and the report's candidate list are the evidence.
2. Delete every top-level test the report lists as removable whose rule a table of cards 20 to 22 or a kept loop flow holds, one flow per loop staying (D5).
   The report lists no subtest or table case, so the loop tests' subtests are cut by hand, each only against a row of those tables or a kept loop flow that holds its rule, and each goes into the rule map with that holder.
   `TestOutboundRead_KnockOffPostMentionsTheOperator` folds into `TestOutboundRead` as the flow's mention rows, its window cases being `TestOperatorMentionsDue`'s.
3. Delete the re-checks of creel's own values (D6): the `AtTheCap` row of `TestInboundRead`'s `BodyOverCreelsCapIsAnsweredNotPosted`, which pins creel's 4096-byte value.
   Keep its `OverTheCap` case in `TestInboundRead`'s flow, asserting no post, one answer and the cursor past the message: the relay's own length check in `inbound.go` answers it.
   Delete too the retention parts of `TestBridgeReceive`'s subtests at `bridgein_test.go:422` and `:806`, whose reaction `TestRetryRules` now holds, keeping each subtest's other assertions.
4. A case that broke before, or guards lost mail or corrupt records or run state, keeps a row (D6).
5. Delete the helpers and `export_test.go` members nothing uses afterwards.
6. Run the report again with the same command.
   Its removable list then covers the kept top-level tests only, so read each test it lists against the row or flow that holds its rule.
   The rule map is the check that every deleted test's and subtest's rule has a holder (D6); where one has none, restore the test or subtest, or add the rule as a row of a kept table or flow, before this card's commit.

Record under `## Rule map` in `.scratch/test-cut-figures.md` each deleted top-level test, subtest and table case, the loop tests' subtests among them, under the family whose row or flow holds its rule, and write those rule-map lines into this card's commit message body.
No production code changes.

**ImpactSummary:** Test-only over `internal/slackengine`: report-listed tests, the subtests a row or flow covers and the creel-value re-checks go, one flow per loop stays; production code stays as it is.
