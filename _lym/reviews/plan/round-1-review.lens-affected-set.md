```yaml
lens: affected-set
outcome: reported
```

**Lens: affected-set.** For each card's change, I listed what reads or asserts it outside the card and which cards cover that set.

**Sets per change, and the cards that cover them**

- **Card 1** (`WriteHold` judgement moved into `judgeHoldWrite`):
  - The only caller is the closure inside `WriteHold`, and its doc comment is unchanged.
  - Covered by card 1.
- **Card 2** (`syncBoard` and `settleOwedPush` rules):
  - The exported `Sync`, `PusherSync` and `SettleOwedPush` keep their signatures.
  - The comment moves with the rule.
  - Covered by card 2.
- **Card 4** (`boardtest/sync_test.go` and `TestSync_Scenario` deleted):
  - `boardtest/doc.go:8` cites `sync_test.go`. Card 4 covers it.
  - The engine's `sync_integration_test.go` helpers:
    - `newBareRemote` and `newBoardRepo`: card 4 names them as staying.
    - `writeBoardFile` (`:60`): still used by `buildOwnerFixture`, but card 4 does not name it.
    - `bareRemoteHead` (`:69`): only the deleted steps use it, and card 4 does not name it.
    - The engine's `syncFixture`: card 4 does not name it.
  - Partly covered; see F1.
- **Card 5** (`TestHoldWrites`, `TestSetOwners`, `TestRegisterMachine` deleted; `SetHoldSetterBeforePush` added to `export_test.go`):
  - `installReplayers`, `unreachableOrigin` and `failOnSleep` are defined in `ownerset_integration_test.go`. `statuspushed_integration_test.go` also uses them, and card 6 deletes that file's tests.
  - The `ownerFixture` family (`newOwnerFixture`, `buildOwnerFixture`, `originOwners`) is used by `statuspushed_integration_test.go`. That covers `TestBoard_SetStatusPushed` and `TestBoard_DoneMarkLands…` as well as `TestBoardWrites_UnderTheSkipVariables`.
  - `export_test.go:1-3` has a file header that lists what the file exposes.
  - Partly covered; see F1 and F3.
- **Card 6** (push, status and replay tests deleted):
  - `TestPush_BoardReplay` uses helpers defined in `originreconcile_integration_test.go`, the file card 7 empties:
    - `entryJSON`: `pushreplay_integration_test.go:62`.
    - `writeRunStatus`: `:124-125`.
    - `titledEntryJSON`: `:160`.
  - It also uses `reconcileTaskHub` (`:116`) and `pushedPairHub` (`:233`) from `hubtemplates_integration_test.go`.
  - Partly covered by cards 6 and 7; see F1.
- **Card 7** (reconcile tests deleted; three helpers moved into `hubtemplates_integration_test.go`):
  - Card 7 moves `publishReconcilePairs`, `addPublishedPair` and `publishBoard`.
  - It leaves out the helpers in the same file that other files still use:
    - `entryJSON` (`:45`): used by `endedset_integration_test.go` and `pushreplay_integration_test.go`.
    - `titledEntryJSON` (`:40`) and `writeRunStatus` (`:117`): used by `pushreplay_integration_test.go`.
  - Partly covered; see F1.
- **Card 8** (`//testtiming:keep` directives moved onto `TestPromoteVerbs`):
  - The reader is `cmd/testtiming`, which aborts the run on a misplaced directive.
  - Covered by card 8.
- **Card 10** (`refuseSandboxProfile` and `refuseBeamOrchOutsideBeam` deleted):
  - No reference outside `runsettings.go` (grep found none).
  - The refusal words that `TestCLI`'s steps assert are unchanged.
  - Covered.
- **Card 12** (13 intake tests deleted; `PATTERN-tent-exits.md:72` repointed):
  - The PATTERN line is covered by card 12. The other matches are docs/research measurement records, which are exempt.
  - The strand rows card 12 plans use helpers in `intakestrand_test.go`:
    - `newStrandBoard` (`:66`).
    - `verdicts` (`:78`).
    - `issueNumbers` (`:167`).
    - `newTestShuttle`, which the kept `newIntakeStrand` calls (`:54`).
  - Card 12's Uses names only `newIntakeBoard`, `newIntakeStrand` and `fakeInbox`, and says the helpers only deleted tests used go with them.
  - Partly covered; see F2.
- **Card 13** (`TestCLI` steps cut):
  - The step functions live in `account_test.go`, `projectsettings_test.go` and `verbs_test.go`.
  - Card 13's step 5 covers the helpers and files it leaves unused.
- **Card 16** (`LineFits` and the body checks moved to `mailrules.go`):
  - `LineFits` has importers outside the package: `relayengine/relay.go`, `relayengine/answerer.go`, `loomcli/decision.go`, `creelcli/peermail.go`, `slackengine/bridgeout.go` and `slackengine/bridgein.go`. Inside the package, `creelengine/reply.go` and `creelengine/client.go` use it.
  - The name and signature are kept, so these need no edit.
  - The ratchet `cmd/lym/filelength_test.go:35` is covered by card 16.
  - Only docs/research measurement records mention `verbs.go`, and they are exempt.
- **Card 17** (creelengine builders moved into `rig_test.go`):
  - The users are in the same package. The `hubPair` methods in `outbound_test.go` stay where they are.
  - Covered.
- **Card 19** (`newRig`, `newHookRig` and `rig.addHub` deleted):
  - Grep found no user outside `creelcli/cli_test.go`.
  - Covered.
- **Card 24** (slackengine stand-ins moved):
  - The users are in the same external package (the outbound, keeper and relay harnesses embed `*harness`).
  - Covered.
- **Card 26** (cap tests):
  - The counter is `scankit` (`buildercalls.go:19-25`). It reads only call sites, so no other file needs to change.
  - Covered.

**Findings**

- **F1 — LOW, consistency.** Location: cards 4, 5, 6 and 7 (`_lym/plan/04-…`, `05-…`, `06-…`, `07-…`).
  - Summary: the lists of shared boardengine test helpers that cards keep, move or delete miss helpers other files still use, and cards 6 and 7 have no After edge between them.
  - Card 7 moves three helpers but leaves out `entryJSON`, `titledEntryJSON` and `writeRunStatus`. It also plans to remove its emptied file. Card 6's flow takes over `TestPush_BoardReplay`, which needs those helpers, and `TestEndedSetOnOrigin` uses `entryJSON` too.
  - Card 5 says its fixtures stay "for `TestBoardWrites_UnderTheSkipVariables`". It does not mention `installReplayers`, `unreachableOrigin`, `failOnSleep` or `originOwners`, which card 6's other targets also use.
  - Card 4 leaves `writeBoardFile`, `bareRemoteHead` and the engine's `syncFixture` unnamed.
  - The general rule "helpers only they used go" keeps compiling code safe. But no card says which file the cross-card helpers end up in.
  - Evidence:
    - `originreconcile_integration_test.go:40`, `:45`, `:117`.
    - `pushreplay_integration_test.go:62`, `:116`, `:124`, `:160`.
    - `endedset_integration_test.go` (uses `entryJSON`).
    - `ownerset_integration_test.go:31-38` and `:227`.
    - `statuspushed_integration_test.go:25`.
    - `sync_integration_test.go:60`, `:69`.
  - Fix: add the cross-file helpers to card 7's move list (into `hubtemplates_integration_test.go`). Alternatively, name them as staying for card 6's flow, and add `5-boardengine-writer-flow` to card 7's After or order cards 6 and 7.
- **F2 — LOW, consistency.** Location: card 12 (`_lym/plan/12-boardcli-intake-flow.md`).
  - Summary: the strand rows that `TestIntakeFlow` keeps are built today on `newStrandBoard`, `verdicts`, `issueNumbers` and `newTestShuttle`. Card 12's Uses and keep list leave these out, while its delete rule ("helpers only they used go") covers them.
  - Evidence: `internal/boardcli/intakestrand_test.go:32`, `:54`, `:66`, `:78`, `:167`.
  - Fix: list these helpers under Uses or the keep list.
- **F3 — NIT, consistency.** Location: card 5, `internal/boardengine/export_test.go`.
  - Summary: card 5 adds `SetHoldSetterBeforePush` to `export_test.go`, whose header lists what the file exposes (run-lock judgement, start places, promote entry points). No card updates the header.
  - Evidence: `internal/boardengine/export_test.go:1-3`.
  - Fix: card 5 adds the hold-setter hook to the header.

I created no throwaway repositories.

Tool calls:
1. Grepped for users of `newRig`, `newHookRig` and `addHub` outside `cli_test.go`, for `refuseSandboxProfile` and `refuseBeamOrchOutsideBeam` references, and for test mentions in the packages' `doc.go` files. Step 1 never searched for these readers.
2. Grepped the repository for citations of the deleted boardengine and intake tests and test files. Step 1 checked pattern backgrounds only, not code comments or other docs.
3. Read `docs/research/no-fake-other-modules/mail-board.md` for rig and harness names, and searched docs for `verbs.go` and body-check mentions. Neither had been read.
4. Mapped cross-file users of the helpers defined in the deleted boardengine test files. Step 1 had only the per-file function maps.
5. Checked where `statusText`, `entryJSON`, `writeRunStatus` and `parentOfBoxed` are defined, the `addPublishedPair` body, and `pushreplay_integration_test.go`'s uses. These were needed to confirm the transitive helper set.
6. Read `newIntakeStrand`, `newStrandBoard` and `verdicts` in `intakestrand_test.go`, and checked users of the boardtest sync helpers and `writeBoardFile`/`bareRemoteHead` in `sync_integration_test.go`. Step 1 had only the helper names.
