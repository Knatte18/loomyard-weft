```yaml
lens: affected-set
outcome: reported
```

Lens affected-set: for each output, symbol or helper a card changes or removes, I found what reads it and checked which cards cover that set.

**Per change: the set found, and the cards that cover it**

- **`withoutFinalizeEntered` gains an error (card 5).** Callers: `replayWeft` and `replayBolt` (`replay.go:475,741`) and `readOriginEnded` (`originreconcilemoves.go:607`). Card 5 lists all three, so the set is covered.
- **`endedDone` and `endedRemoved` deleted (card 5).** Users: `replay.go` and `landingRunDone` (`landing.go:201`). Card 5 covers both.
- **`runStatusRows`, `readRunStatusRows` and the row constants deleted (card 5).** Only `replay.go` uses them, so the set is covered.
- **`TestRecordsReplay`'s `EndedSet` group moves out (card 5).** `ReadEndedSetForTest` (`export_test.go:1054`) keeps a caller at `boltreplayers_integration_test.go:108`, which card 6 keeps. Covered, with no dead helper left behind.
- **`statusAtCommit`, `plantTwoTransitions` and `TestReturnToPreviousTransition` deleted (card 4).** The only uses are `codetipsettle.go:94` and `codetipsettle_integration_test.go`. Covered.
- **`UpstreamRunUnfinished` gains a seam refusal (card 4).** Callers: `fabriccli/anchordeps.go:177`, reached from `fabriccli/anchor.go:290`. Card 4's ImpactSummary names only `battencli`, so it misses this caller (F4).
- **`IsSeedCommit` and `underSubtree` deleted (card 6).** Users: `replay.go:754`, `seedsignature_test.go:53` and `stencilcommit.go:100-127`. Card 6 covers the code, but the `stencilcommit.go` file-comment edit its Intent names is under no target (F3).
- **`StencilSource` and `StencilBaseByStamp` moved (card 2).** Users:
  - `stencilcli/cli.go:159,183` (`Command`) and `stencilcli/diff.go:105` (`runDiffOne`);
  - `cmd/lym/stencilseed.go:59` (`seedStencils`) and `:120,130` (`seedStencilsAt`);
  - `warpforward_integration_test.go:182,222` and `stencilhistory_integration_test.go`.

  Card 2 covers all of them. No `PATTERN.md` entry, `pattern/` background or doc names the moved symbols or the deleted file.
- **`fabricengine/doc.go:327` (the sentence saying the replay's Finalize check "still uses shedrun or shedengine").** Card 5 edits `doc.go`. Covered.
- **`Fabric.Pull` up-front seam refusal (card 5).** Every test that calls `Pull` or `PullHub` builds a hub through `hubforge` or a fixture built on it. `parenttips_integration_test.go` and `landingshed/finalize_test.go` call only `FastForwardPair`, a fake in the second case. No test outside the cards meets the refusal, so the set holds.
- **`replay_integration_test.go` drops its `internal/boardengine` import (card 6).** That file defines the shared helpers `boardEntry`, `boardFileOf`, `withBoardStatus`, `withBoardTitle`, `boardTitles` and `statusJSON` (`replay_integration_test.go:161-232`). Users outside it:
  - `pushclasses_integration_test.go:202`: no card;
  - `boltpullfirst_integration_test.go:451-464`: card 8, which comes after card 6;
  - `boltreplayers_integration_test.go:139`: card 6 moves that subtest;
  - `onerepository_lifecycle_integration_test.go`: card 6 moves that test.

  The set is only partly covered (F1).
- **`TestOneRepositorySecondMachine_AdoptPullAndReplay` moves whole to `internal/boardengine` (card 6).** It relies on helpers that live in other `fabricengine` test files, which `boardengine`'s external tests cannot import. No card names their new home (F2).

**Findings**

- **F1. BLOCKING, consistency, card 6 (`_lym/plan/06-replay-classification.md`).**
  - Card 6 says `replay_integration_test.go` drops its `internal/boardengine` import, but that file defines the board and status helpers other fabric test files use.
  - Members the card misses:
    - `pushclasses_integration_test.go:202` (`boardFileOf`, `boardEntry`, `withBoardStatus`), which no card covers.
    - `boltpullfirst_integration_test.go:451-464` (`boardFileOf`, `boardEntry`, `withBoardTitle`, `boardTitles`), which only the later card 8 moves.
  - Card 6's commit therefore fails to compile the `fabricengine` test package, and the card does not say where the helpers go.
  - Evidence: `replay_integration_test.go:161-232`, `pushclasses_integration_test.go:202`, `boltpullfirst_integration_test.go:451-464`.
- **F2. MEDIUM, consistency, card 6.**
  - The whole-test move of `TestOneRepositorySecondMachine_AdoptPullAndReplay` to `internal/boardengine`'s external tests needs helpers from other `fabricengine` test files. The card names no new home for them.
  - The helpers:
    - `oneRepoPairFabric`, `oneRepoPushRecords`, `oneRepoRecordsTip` and `oneRepoBoardSlugs` (`onerepository_lifecycle_integration_test.go:111-178`);
    - `refLines`, `namespaceHeadsPrefix` and `namespaceBoardRef` (`clone_singlerepo_integration_test.go:32-37`);
    - `namespaceTagsPrefix` (`onerepository_lifecycle_integration_test.go:34`);
    - `boardFileOf`, `boardEntry` and `statusJSON` (`replay_integration_test.go`).
  - `TestOneRepositoryOrigin_ReconcileAndCleanupSeeTheNamespace` stays behind and still uses `oneRepoPushRecords`.
  - Evidence: `onerepository_lifecycle_integration_test.go:111-178,300-340`, `clone_singlerepo_integration_test.go:32-37`.
- **F3. LOW, consistency, card 6.**
  - The Intent says "`stencilcommit.go`'s file comment stops naming the test for a droppable seed commit", but `internal/fabricengine/stencilcommit.go` is under no target label; only the `IsSeedCommit` member is under Delete.
  - Evidence: `stencilcommit.go:100-127`.
- **F4. LOW, consistency, card 4 (ImpactSummary).**
  - The summary names "the only caller, `battencli`'s give-up", but `UpstreamRunUnfinished`, which gains the new seam refusal, is called by `fabriccli`'s anchor deps. That caller is missing from the blast radius.
  - Evidence: `fabriccli/anchordeps.go:177`, `fabriccli/anchor.go:290`, `battencli/codetipsettle.go:76`.

**Tool calls**

1. Greps for the helper users and the deleted symbols across packages, plus the name of the function enclosing `originreconcilemoves.go:607`. The manifest had only counts per file, not the line sites.
2. A grep of the docs, scans and backgrounds for the moved and deleted symbol names. The manifest held no doc or PATTERN search.
3. A grep of `PATTERN.md`, `pattern/` and the package docs for the cut imports, and for scans naming the stencil packages. Same reason.
4. A read of the bound-package list in `PATTERN-cwd-resolution.md`, the `Source` lines of `stencilstore/doc.go` and the stencil and seed mentions in `fabricengine/doc.go`, to confirm none names a moved symbol.
5. A scan for test files that call `Pull`, `PullHub` or `FastForwardPair` without `hubforge`, to find who meets card 5's new refusal.
6. A check of those two files' call sites and of where `newPairFixture` lives. That showed `pushclasses_integration_test.go` is the fixture file that depends on the board helpers.
