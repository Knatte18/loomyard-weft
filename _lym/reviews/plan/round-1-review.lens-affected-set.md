```yaml
lens: affected-set
outcome: reported
```

Affected-set lens: what each card's change forces outside the card, and whether a card covers it.

**Per change: the set found, and the cards that cover it**

- **Card 5, `runpusher.Deps` loses `Notify` and `Sleep`, `NewDeps` re-signed.**
  - Set: `internal/loomcli/pusher.go` (the only production `NewDeps` caller), `internal/loomcli/pusher_test.go:89` (asserts `Notify` is set), `internal/runpusher/run_test.go:61-91` (`runFake`), `internal/runpusher/newdeps_integration_test.go`.
  - Covered by card 5: `pusherDeps`, `TestPusherDeps`, `TestRun`, `runFake`, `TestNewDeps_Conditions…`.
- **Cards 5 and 19, `PushUntilLanded` and `internal/runpusher/pushuntillanded.go`.**
  - Set: `run.go`, `battencli/wire.go:1802`, `runpusher/doc.go`, `cmd/lym#unboundedWaitFiles`. No test calls it.
  - Covered by cards 5 and 19.
- **Card 2, `NetworkNotice`, `networkNotice` and `networkRestepWaits`.**
  - Set: `sheddriver/drive.go`, `driverules.go`, `driverules_test.go`.
  - Covered by card 2 through `TestDecideDrive`, `goDriver.*` and the delete list.
- **Card 8, `RunCommitsAhead` widened.**
  - Set: `runpusher/run.go:64`, `runpusher/start.go:101`, `fabricengine/pusherreads_integration_test.go:39`, `adoptcli/adopt_integration_test.go:103` (asserts ahead == true, which a wider read keeps).
  - Covered.
- **Card 7, spawns start the pusher; `statusPushRequest` stops setting `PauseSlug`, `TeardownSlug` and `ParentLocked`; `parentLockHeldBy` deleted.**
  - Set: `fabricengine/spawn_status_integration_test.go`, whose subtests are `PrimePushesRecordsOnlyUnderTheGateSlug` (line 50 asserts the `PauseSlug`/`TeardownSlug` fields), `TaskPairPushesBothSidesUnderItsOwnSlug`, `PairWhoseSlugHoldsAParentLockSpawnsParentLocked` (line 104) and `UnreadableParentLockRecordsLeaveItUnmarkedAndWarn` (line 109).
  - Also in the set: `fabricengine/export_test.go:362-364`, `fabricengine/pendingflags.go:88`, `fabricengine/teardownlock.go:89-113`.
  - Partly covered: card 7 lists `TestSpawnStatusPush` but accounts only for a new red-first row. See finding 2.
- **Card 7, `boardengine.SpawnSync` launches the pusher.**
  - Set: callers `heddlecli/cli.go:173` and `tendercli/deps.go:154` (signature unchanged), `boardengine/doc.go:352`, the `boardengine/spawn.go` comments, and `DeferrableSyncFlag` (`spawn.go:18-20`).
  - Covered apart from the flag. See finding 3.
- **Card 12, `landingshed.Deps` loses `ArchiveParentMerge`, `OriginParentHoldsWork`, `ParentCommitsOriginLacks` and `PushRecords`; `parentMergeArchiver` deleted.**
  - Set: `landingshed/deps.go`, `finalize.go:816-981`, `finalize_owner.go:179-191`, `finalize_test.go`, `loomcli/landingdeps.go:190,928`, `testkit/envkit/envkit.go:97`.
  - Also in the set: `fabricengine.ArchiveParentMerge` (`fabricengine/handover.go:494`), its test `fabricengine/archiveparent_integration_test.go`, and its doc line `fabricengine/doc.go:162`.
  - Partly covered: card 12 covers the `landingshed`, `loomcli` and `envkit` members and misses the `fabricengine` members. See finding 1.
- **Card 10, new `held_back` class.**
  - Set: `fabricengine/failedpush.go:276` (the `FailedPushWayForward` switch), `fabriclayout/pushtypes.go`.
  - Covered by card 10.
- **Card 21, `statusFormatSessions` gains a `#()` field.**
  - Set: `reedengine/windowsize_test.go:60` (compares against the constant, so it adapts), `bar_test.go:115` (loop scan, unaffected), `bindings_test.go`.
  - Covered.
- **Card 6, the pusher verb's command line and flags.**
  - Set: `loomcli/cli_test.go:60-66` (a missing `--worktree`, unchanged), `runpusher/start_test.go`, `loomcli/pusher.go`, both packages' `doc.go`.
  - Covered.
- **Card 19, `teardownPushSeams` re-signed.**
  - Set: `battencli/wire.go` and `battencli/teardownpush_integration_test.go`.
  - Covered by `battenCLI.wire` and the two named tests.
- **Card 1, the template keys.** No doc or fixture lists the fabric template keys apart from `TestConfigTemplate` (only `docs/research/weft-main-push-race.md`, a research note, mentions fabric keys). Covered.

**Findings**

1. **BLOCKING, consistency, `_lym/plan/12-finalize-local-landing.md` (Delete `internal/loomcli#parentMergeArchiver`).**
   - Summary: card 12 deletes the only production caller of `fabricengine.ArchiveParentMerge`. That leaves the function reachable only from `internal/fabricengine/archiveparent_integration_test.go`, which breaks `PATTERN-test-only-code`. Its line in `fabricengine/doc.go:162` is left naming it as a hand-over step. No card deletes the function or its test, or edits the doc line.
   - Evidence: the only non-test caller is `internal/loomcli/landingdeps.go:928` (inside `parentMergeArchiver`); the definition is `internal/fabricengine/handover.go:494`; the doc line is `internal/fabricengine/doc.go:162`.
2. **MEDIUM, consistency, `_lym/plan/07-spawns-start-the-pusher.md` (`internal/fabricengine_test#TestSpawnStatusPush`).**
   - Summary: card 7 stops setting `PauseSlug`, `TeardownSlug` and `ParentLocked` and deletes `parentLockHeldBy`. The existing subtests that assert those fields break, and the card neither lists nor dispositions them: `PrimePushesRecordsOnlyUnderTheGateSlug` (line 50), `PairWhoseSlugHoldsAParentLockSpawnsParentLocked` (line 89, assertion at 104) and `UnreadableParentLockRecordsLeaveItUnmarkedAndWarn` (line 109). The card describes `TestSpawnStatusPush` only as a new red-first test.
   - Evidence: `internal/fabricengine/spawn_status_integration_test.go:27,50,55,89,104,109`.
3. **LOW, scope, `_lym/plan/07-spawns-start-the-pusher.md` (`internal/boardengine#spawnSync`).**
   - Summary: once `spawnSync` launches `loom pusher --board`, nothing passes the hidden `--deferrable` flag (`boardengine.DeferrableSyncFlag`) or reaches its deferral path. The card leaves both standing and says nothing about them; the board pusher re-implements the pause yield through `pauserecord.GateCovered` (card 6).
   - Evidence: `internal/boardengine/spawn.go:18-20,34`; `internal/boardengine/doc.go:352`.

**Tool calls**

1. Grep for the removed and re-signed symbols (`PushUntilLanded`, `teardownPushSeams`, `NewDeps`, `Notify:`, `parentLockHeldBy`, the network notice, the landing seams). The manifest had no repository-wide search for them.
2. Grep for the production callers of `ArchiveParentMerge`, the `finalize_owner`/`finalize` uses, the template keys and docs naming fabric keys. Needed to tell whether card 12's deletions orphan anything.
3. Grep for runpusher test seams, `RunCommitsAhead` callers, switches over failure classes, bar format tests and pusher argument assertions. These readers were outside the manifest.
4. Read the reed bar tests and the loom CLI test hits. Needed to confirm whether those assertions break.
5. Grep for `deferrable` uses, readers of the spawn request fields, and comments naming the old push. These are readers of card 7's changes that the manifest lacked.
6. Read the `spawn_status_integration_test.go` subtest names and the pending-flags code. Needed to name the subtests finding 2 drops.

No throwaway repositories were created.
