# Card 18 — creelengine-cut

**Custom:**
- `internal/creelengine#`
- `.scratch/test-cut-figures.md`

**After:**
- `1-boardengine-hold-judgement`
- `14-creelengine-tenting-rules`
- `15-creelengine-delivery-action`
- `16-creelengine-mail-rules`
- `17-creelengine-rig`

**Intent:** The one deletion card of `internal/creelengine`, as the parent's added decisions order.
The type is `Custom` because the members it deletes are named by the redundancy report at run time, across the package's internal and external test files.

1. Run `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/creelengine -out .scratch/test-redundancy-test-cut-board-creel-slack.md`.
   The package holds no tier2 test, so the tags stop at tier1.
   The stderr line `redundancy: ./internal/creelengine (<n> tests)` and the report's candidate list are the evidence.
2. Delete every test, subtest and table case the report lists as removable whose rule a kept row or flow holds: `TestTentingRules`, `TestDeliveryAction`, `TestMailRules`, `TestResolveSender` or a daemon test over the socket.
   The daemon tests over the socket stay as the package's flows (D5).
   `TestStore_Mail`'s cases and the scheduler tests' cases are cut to at least one case per rule family D3 does not move, plus the cases D6 keeps:
   a case that broke before or guards lost mail, a corrupt journal or run state keeps its row.
3. Keep every test a PATTERN background names under its name (D9): `TestDaemon_TentedSenderMail`, `TestStore_TentedSenderMail`, `TestDaemon_CrossHubTentedMail`, `TestStore_TentedMachineMail`, `TestStore_TentedSlackBudget`, `TestPeerProcess_OtherNetNamespace`, `TestCreelStore_DeliverySeamImports` and `TestDaemon_Lifecycle`.
4. Delete the helpers, fixtures and `export_test.go` members nothing uses afterwards.
5. Run the report again with the same command and confirm no kept test lost its only holder.
   When it shows a rule with no holder left, restore the deleted test or case, or add the rule as a row of a kept table or flow, before this card's commit, and run the report again.

Record under `## Rule map` in `.scratch/test-cut-figures.md` each deleted top-level test, subtest and table case, `TestStore_Mail`'s cases among them, under the family whose row or flow holds its rule, and write those rule-map lines into this card's commit message body.
No production code changes, and the package gets no builder cap (D7).

**ImpactSummary:** Test-only over `internal/creelengine`: report-listed narrow tests and cases go, the daemon flows and every PATTERN-named holder stay; production code stays as it is.
