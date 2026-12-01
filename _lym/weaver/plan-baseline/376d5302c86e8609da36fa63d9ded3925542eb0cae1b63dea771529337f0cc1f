# Card 7 — above-fabric-test-imports

**Create:**
- `plan:internal/fabriccli_test#TestOriginCodeTip_ReadsTheMachineThroughTheInstalledCodec` -> `func TestOriginCodeTip_ReadsTheMachineThroughTheInstalledCodec(t *testing.T)`

**Edit:**
- `internal/fabricengine_test#plantRunTransition` -> `func plantRunTransition(t *testing.T, p *pairFixture, slug, codeTip string)`
- `internal/fabricengine_test#TestOriginCodeTip`
- `internal/fabricengine_test#TestOriginCodeTipAnswersUnmovedRefsWithoutReadingHistory`
- `internal/fabricengine_test#TestOriginCodeTipReadsAgainOnceARefMoves`
- `internal/fabricengine_test#TestPushPairAnchored_PushesBothSidesRetriesAndReportsEachSide`
- `internal/fabricengine_test#TestRejectedCodePush_RefusesACommitThisMachineDidNotMake`
- `internal/fabricengine_test#TestSpawnStatusPush`
- `internal/fabricengine_test#hubWithPushedPrimeCode`
- `internal/fabricengine_test#TestOneRepositoryOrigin_ReconcileAndCleanupSeeTheNamespace`

**Delete:**
- `internal/fabricengine_test#boardEntry`
- `internal/fabricengine_test#withBoardTitle`
- `internal/fabricengine_test#withBoardStatus`
- `internal/fabricengine_test#boardFileOf`
- `internal/fabricengine_test#boardTitles`
- `internal/fabricengine_test#recordsFixture.endEntryOnOrigin`

**Uses:**
- `internal/fabricengine#OriginCodeTip`

**Intent:**
Five `internal/fabricengine` test files import a package above fabric today, which the guard of card 9 refuses (D12), so each drops that import here, before the guard lands.

- `transitionplant_helper_test.go` builds a shed status record from `shedengine.Status` at the path `shedrun.TreeRunFileRels` names: hand-written stand-in data for shed, which D12 bars.
  No fabric caller asserts what that record says: `TestOriginCodeTip` blanks `Machine` before comparing, the two other code-tip tests compare one reading with another, and the push tests assert only the rejection and the code tips.
  `readCodeTipFromHistory` reads a machine only when the status record exists at the transition commit (`originreads.go`), and `lastTransitionCommit` finds the transition by its trailer alone, so `plantRunTransition` commits the transition with its trailers on a fabric-owned file holding the code tip and writes no status record; its `machine` parameter goes, and the five callers above drop that argument.
  The code tips the callers plant at one slug differ between plants, so each plant changes the file and makes a commit.
  The read of the machine from the status record at the transition commit is a flow whose outcome rests on shed's codec, so its test moves to the supplying side, `internal/fabriccli`, which installs the real adapter (D13):
  `TestOriginCodeTip_ReadsTheMachineThroughTheInstalledCodec`, tier1 as the code-tip tests are, builds a pair through `internal/hubforge`, commits a transition whose status record is a `shedengine.Status` naming a machine at the path `shedrun.TreeRunFileRels` gives, and asserts `OriginCodeTip` answers that machine and the code tip; a second transition naming another machine answers the newer one.
- `replay_integration_test.go` imports `internal/boardengine` only for the board helpers listed under Delete, whose one caller, `recordsFixture.endEntryOnOrigin` in `pushclasses_integration_test.go`, nothing calls; all six go with the import.
  `TestRecordsReplay` needs no Bolt replayer: its commits touch no path a replayer claims.
- `spawn_status_integration_test.go`'s `AddStartsThePusherOfTheNewPair` subtest makes the pair through `fabriccli.Command()`'s `add` and asserts the pusher spawned for the new pair.
  That spawn is `fabriccli`'s, not fabric's: `Topology.Add` pushes nothing, and the CLI's add starts the pusher through `spawnPairPush` (`PATTERN-fabric-boundary`'s "Unwire and teardown").
  `internal/fabriccli`'s `AddSpawnsThePairPushAndReportsAFailedSpawnWithoutFailing` already holds that the add spawns the push of exactly the new pair, and the `TaskPairNamesBothSides` subtest holds the pusher command line `SpawnPairPush` spawns for a pair, so the subtest goes with the `fabriccli`, `clihelp` and `bytes` imports.
- `landing_integration_test.go`'s `hubWithPushedPrimeCode` and `onerepository_lifecycle_integration_test.go`'s `TestOneRepositoryOrigin_ReconcileAndCleanupSeeTheNamespace` each call `boardkit.InstallReplay`, which registers the board's replayer.
  The verbs these tests drive read no run ledger: `PushPrimeCodeTip`, `LandingCommits`, `AheadByOnly` and `ResetParentToOrigin` reach neither `landingRunDone` nor `runLedger`, and `ReconcileOrigin` with zero `OriginSeams` returns from `readOriginOwners` before it, with no Bolt move to replay on these hubs.
  Both calls go, and so does the `boardkit` import of each of the two files.

These are test files of the merge, landing, replay, push and code-tip concerns, which earlier parts moved without cutting these imports; Shared Decisions records why this part changes them.
All the tests touched stay tier1; the deleted helpers asserted nothing, and the deleted subtest's assertions are held as named above.

**ImpactSummary:** test code only: five `internal/fabricengine` test files drop their imports above fabric, one helper is re-signed with its five callers on this card, six dead board helpers and one duplicate subtest go, and `internal/fabriccli` gains the one test of the machine read through the real codec.

**Commit:** 7: fabric: drop the test imports of modules above fabric
