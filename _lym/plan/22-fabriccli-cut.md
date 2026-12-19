# Card 22 — fabriccli-cut

**Create:**
- `plan:internal/fabriccli_test#builderCallCap` -> `const builderCallCap = 0`
- `plan:internal/fabriccli_test#TestFabricCLITests_StayWithinTheBuilderCallCap` -> `func TestFabricCLITests_StayWithinTheBuilderCallCap(t *testing.T)`

**Edit:**
- `internal/fabriccli#`
- `docs/research/no-fake-other-modules/fabric-batten.md`
- `docs/research/no-fake-other-modules.md`
- `docs/research/README.md`

**Extends:**
- `docs/benchmarks/test-cut-landing-fabric.md`

**Uses:**
- `internal/testkit/scankit#RequireFixtureBuilderCap`

**After:**
- `13-fabriccore-anchor-remove-rules`
- `14-fabriccli-rig-flows`
- `19-redundancy-reports`
- `21-pairteardown-cut`

**Intent:**
Cut `internal/fabriccli`'s narrow tests (D1, D4, D7) by the saved report `.scratch/test-redundancy-test-cut-landing-fabric-fabriccli.md`.
This card touches the package's `_test.go` files, its `doc.go`, and production code only by deleting what nothing calls after the cut.

1. Delete a test when a `fabriccore` row of card 13, a kept `fabriccli` table or a flow of card 14 holds its rule, when it re-checks an engine flow the engine's broad tests hold, when it pins wording, or when it pins a past finding a row or flow covers (D7).
   `TestCommand_CloneFlow`, `TestCommand_AddAndReconcileOverOneHub`, `TestCommand_PushAndSyncFlow`, `TestCommand_RemoveScenario` and `TestCommand_CleanupRemoveScenario` go where `TestCommand_PairLifeFlow` holds their steps,
   `TestAcquireBranchLock_WritesTheLandingsAStandingMarkOwes` only when every parent shape of its table is a `TestCommand_Anchor` step, and otherwise it stays, a tier1 test of a destructive-adjacent backstop whose rows no core row holds;
   and `TestRemover` where card 13's `RemoveRequest` rows and the pair-life flow hold its rules, its gone-worktree and reconcile-error rows going to the `RemoveRequest` rows of `TestRemoveVerdict`.
   `TestReconcileForRemove_FailsWhenTheRecordsRepositoryIsMissing` stays: it is the one test of the refusal of a records-side error other than a remote not configured, which guards a destructive verb.
2. Delete the `TestChangeAnchor` rows over `anchorFake`'s seams for fabric, cwd, board and lock reads, once card 13's rows and the anchor flow hold their rules (D4).
   Its seams for reed, dobbies, hibernation, relay and gates stay as standing fakes with the rows over them.
   The kept rows build on the fabric, board and lock seams too, since `refuseAnchorChange` reads the move record and the owner before the reed check (anchor.go:212-251),
   so those seams stay for the kept rows alone, as D4 keeps a removed stand-in a kept test builds on.
   Each answers benignly by default (no move record, no foreign owner, the driver lock free, no unfinished run),
   and a kept row still sets the failure or standing record its check needs (`applyErr`, `applyKeepsRecord`, `finishErr`, `lockErr`, `endErr` or `recordFound`), as it does today.
   Before the cut, read each kept row of `TestChangeAnchor` and confirm that every check still holds with the seams it keeps.
3. `internal/fabriccli/requiredseams_integration_test.go` stays (D6). Move every other hub or repository builder of the package's test files into `broadrig_test.go` or delete it, bar those kept standing-fake tests build on (D5), and every helper or export nothing uses after the cut.
4. `builderbudget_test.go` (tier0, package `fabriccli_test`): `TestFabricCLITests_StayWithinTheBuilderCallCap` calls `scankit.RequireFixtureBuilderCap` over `internal/fabriccli` with `builderCallCap` at the post-cut count (the `0` is a placeholder), advising a `fabriccore` row or a flow step. It adds under 0.3 seconds to one tier0 run.
5. `internal/fabriccli/doc.go` gains a paragraph on the rig, the flows, the `fabriccore` rows and `anchorFake`'s kept seams.
6. In `docs/research/no-fake-other-modules/fabric-batten.md`'s `fabriccli` section (D11): the `anchorFake` row for hub, anchor, owner, lock and move-record reads says it is removed elsewhere, replaced by `fabriccore` rows and `TestCommand_Anchor`'s steps,
   and kept, answering benignly unless a row's check needs a failure or standing record, only for `TestChangeAnchor`'s rows over reed, dobbies, hibernation, relay and gates;
   the row for reed, dobbies, hibernation, relay and gates stays, naming `TestChangeAnchor` as the test it is kept for.
   `docs/research/no-fake-other-modules.md`'s preamble `outcome` gains that the landing, teardown and fabric CLI stand-ins of D4 went, bar the standing fakes, per `PATTERN-research-preamble`;
   its `status` stays `acted-on`, and its index entry in `docs/research/README.md` takes the same outcome line.
7. Add a `### fabriccli` part to the figures file's `## Deleted tests`, naming for each deleted test file the row or flow step now holding each rule (D7).

**ImpactSummary:** Test-only across internal/fabriccli's test files and doc.go, plus its inventory rows and the inventory's preamble and index entry; production changes only by deleting code nothing calls after the cut.

**Commit:** 22: Cut fabriccli's narrow tests to the fabriccore rows and the verb flows
