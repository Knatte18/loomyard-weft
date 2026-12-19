# Card 17 — creelengine-cut

**Custom:**
- `internal/creelengine#`
- `.scratch/test-cut-figures.md`

**After:**
- `1-boardengine-hold-judgement`
- `13-creelengine-tenting-rules`
- `14-creelengine-delivery-action`
- `15-creelengine-mail-rules`
- `16-creelengine-rig`

**Intent:** The one deletion card of `internal/creelengine`, as the parent's added decisions order.
The type is `Custom` because the tests it deletes are named by the redundancy report at run time, across the package's internal and external test files, and its cases by the rows that hold them.

1. Run `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/creelengine -out .scratch/test-redundancy-test-cut-board-creel-slack.md`.
   The package holds no tier2 test, so the tags stop at tier1.
   The stderr line `redundancy: ./internal/creelengine (<n> tests)` and the report's candidate list are the evidence.
2. Delete every top-level test the report lists as removable whose rule a kept row or flow holds: `TestTentingRules`, `TestDeliveryAction`, `TestMailRules`, `TestResolveSender` or a daemon test over the socket.
   The daemon tests over the socket stay as the package's flows (D5).
   The report lists no subtest or table case, so `TestStore_Mail`'s cases and the scheduler tests' cases are cut by hand, each only against a row of those tables or a kept flow that holds its rule, down to at least one case per rule family D3 does not move, plus the cases D6 keeps:
   a case that broke before or guards lost mail, a corrupt journal or run state keeps its row.
   Each cut case goes into the rule map with its holder.
3. Keep every test a PATTERN background names under its name (D9): `TestDaemon_TentedSenderMail`, `TestStore_TentedSenderMail`, `TestDaemon_CrossHubTentedMail`, `TestStore_TentedMachineMail`, `TestStore_TentedSlackBudget`, `TestPeerProcess_OtherNetNamespace`, `TestCreelStore_DeliverySeamImports` and `TestDaemon_Lifecycle`.
4. Delete the helpers, fixtures and `export_test.go` members nothing uses afterwards.
5. Run the report again with the same command.
   Its removable list then covers the kept top-level tests only, so read each test it lists against the row or flow that holds its rule.
   The rule map is the check that every deleted test's and case's rule has a holder (D6); where one has none, restore the test or case, or add the rule as a row of a kept table or flow, before this card's commit.

Record under `## Rule map` in `.scratch/test-cut-figures.md` each deleted top-level test, subtest and table case, `TestStore_Mail`'s cases among them, under the family whose row or flow holds its rule, and write those rule-map lines into this card's commit message body.
No production code changes, and the package gets no builder cap (D7).

**ImpactSummary:** Test-only over `internal/creelengine`: report-listed narrow tests, and the cases a row or flow covers, go, the daemon flows and every PATTERN-named holder stay; production code stays as it is.
