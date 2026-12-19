```yaml
lens: repo-invariants
outcome: reported
```

Lens: repo-invariants. For each card I checked three kinds of invariant: test seams and the tier-tag rules, doc text a card falsifies, and card order against each card's own gate.

## Per-card list

| Card | Test seams and tier tags | Doc text | Card order |
|---|---|---|---|
| 1 | The new tier0 table goes in "an internal test file", with no file named. `package boardengine` also holds the tier1 `*_integration_test.go` files. **At risk** (F1). | `boardengine/doc.go` describes behaviour, not layout. Held. | Held. |
| 2 | Same as card 1. **At risk** (F1). | Held. | Held. |
| 3 | Adds a row to tier0 `replay_test.go`. Held. | Held. | Held. |
| 4 | `broadrig_test.go` holds no test function, so `tiertags_test.go` and `tierpurity_test.go` do not scan it. Held. `TestSyncFlow` (tier1) has no file named. **At risk** (F1). | **Broken** (F2): the `boardtest/doc.go` rewrite keeps a build-tag claim the repository forbids, and leaves line 3 false. | Held. `newBareRemote` and `newBoardRepo` keep their users. |
| 5 | `SetHoldSetterBeforePush` sits in `export_test.go`, so it is test-only. Held. No file named for the tier1 flow. **At risk** (F1). | Held. | **Broken, minor** (F3): the card does not say to remove the test files its deletions empty. |
| 6 | No file named for the tier1 flow. **At risk** (F1). | Held. | Held. The card removes emptied files and runs after cards 3 and 5. |
| 7 | No file named for the tier1 flow. **At risk** (F1). The moved helpers stay in a support file. Held. | Held. | Held, but one claim is wrong (F4). |
| 8 | The deleted tests live in tier0 `store_test.go` and `board_test.go`, both `package boardengine_test`, and `newTestBoard` is at `board_test.go:270`. The new tests' files are not named. **At risk** (F1). | Held. | Held. |
| 9 | Builders move into the support file. Held. | Held. | Held. |
| 10 | Internal tier0 table, no file named. **At risk** (F1). | `boardcli/doc.go:150` still holds. Held. | Held. |
| 11 | Same as card 10. **At risk** (F1). | `boardcli/doc.go:124` still holds. Held. | Held. |
| 12 | `TestIntakeFlow` is tier0 and the deleted tests' files are tier0. Held. | `PATTERN-tent-exits` is listed by the card. Held. | Held. |
| 13 | Held. | Held. | Held. |
| 14 | New types only, and no shared struct gains a field. Held. Tier0 table with no file named. **At risk** (F1). | `creelengine/doc.go:72-88` describes behaviour D2 keeps. Held. | Held. |
| 15 | Same as card 14. **At risk** (F1). | Held. | Held. |
| 16 | Same as card 14. **At risk** (F1). `mailrules.go` holds no wait, and the `verbs.go` ratchet is lowered in the card. Held. | Held. No doc or scan names `LineFits` or `validateBody` by file. | Held. |
| 17 | `rig_test.go` is a support file. Held. | Held. | Held. |
| 18 | Held. | Held. | Held. |
| 19 | The `rig` test struct is not reflectively tested. Held. | Held. | Held. No other creelcli file calls `newRig`, `newHookRig` or `addHub`. |
| 20 | Held. | Held. | Held. |
| 21 | slackengine has no internal file with tests, only `export_test.go`, so a new file is needed and none is named. **At risk** (F1). | Held. | Held. |
| 22 | Same as card 21. **At risk** (F1). | Held. | Held. |
| 23 | Same as card 21. **At risk** (F1). `relay.go` is listed in `unboundedWaitFiles`. Held. | Held. | Held. |
| 24 | `rig_test.go` is a support file. Held. | Held. | Held. |
| 25 | Held. | Held. | Held. |
| 26 | The three tier0 cap tests have no file named. The creelcli one goes in `package creelcli`, whose `cli_test.go` and smoke files are tier1 and tier2 and call `gitkit`. **At risk** (F1). | Held. | Held. Every cut card comes before it. |

## Findings

**F1 — LOW, design**
- Location: cards 1, 2, 4–8, 10, 11, 14–16, 21–23 and 26.
- Summary: these cards create tests at a stated tier but never name the file that holds them.
  - `cmd/lym/tiertags_test.go:2-7` fails any test file whose test functions name two tiers.
  - `cmd/lym/tierpurity_test.go:2-6` bans `gitkit` and other spawns in a tier0 file.
  - Several of these packages mix tier0 and tier1 test files (`package boardengine` has `holdwrite_integration_test.go` and others; `package creelcli` has `cli_test.go`). Card 26's creelcli cap test is the sharpest case.
- Fix: name a new file per tier for each such test, for example `internal/creelcli/buildercap_test.go`, or state that each new tier0 test gets a file of its own.
- Evidence: `cmd/lym/tiertags_test.go:2-7`, `cmd/lym/tierpurity_test.go:2-6`, and the package and tier census of the boardengine and creelcli test files.

**F2 — LOW, consistency**
- Location: `_lym/plan/04-boardengine-sync-flow.md`, Intent, the `boardtest/doc.go` line.
- Summary: the card re-points `boardtest/doc.go:8` at `bench_cli_test.go` alone, but keeps its claim that the git and integration suites sit behind the `integration` build tag.
  - `tiertags_test.go:4` says no test file carries a tier build tag, and `bench_cli_test.go` carries none.
  - Line 3, which says each boardengine `*_test.go` unit-tests the source file beside it, stays as written. Card 4's `broadrig_test.go` and its cross-file flows make that false too.
- Fix: rewrite both doc lines so they say the suites run at tier1 through `tiergate.Require`, and drop the per-source-file claim.
- Evidence: `internal/boardengine/boardtest/doc.go:3`, `:8`; `cmd/lym/tiertags_test.go:4`.

**F3 — NIT, consistency**
- Location: `_lym/plan/05-boardengine-writer-flow.md`, Intent, the "Deleted" paragraph.
- Summary: after the deletions, `holdwrite_integration_test.go` holds only `requireHoldRefusal`, whose one user is the deleted test, and `registrysetter_integration_test.go` holds nothing but imports. Left in place, unused imports fail the build. Cards 6 and 7 state that an emptied test file is removed; card 5 does not.
- Fix: add "a test file the deletions empty is removed".
- Evidence: `internal/boardengine/holdwrite_integration_test.go:20-33`; `internal/boardengine/registrysetter_integration_test.go:1-54`.

**F4 — LOW, consistency**
- Location: `_lym/plan/07-boardengine-reconcile-flow.md`, Intent, the paragraph on the moved helpers.
- Summary: the card says `addPublishedPair` calls `publishBoard`, and moves `publishBoard` beside the registrations on that ground. `addPublishedPair` calls only `hubforge.AddPairWith` and `gitkit`, so the stated reason for the move is false.
  - `entryJSON`, `titledEntryJSON`, `writeRunStatus` and `teardownRecorder` stay in `originreconcile_integration_test.go`, and `endedset_integration_test.go` and `pushreplay_integration_test.go` use them too. Card 6's flow may still need them, so the file is not empty when card 7 runs.
- Fix: correct the call chain, move `publishBoard` only if its remaining users need it there, and name `entryJSON`, `titledEntryJSON`, `writeRunStatus` and `teardownRecorder` as staying while a flow uses them.
- Evidence: `internal/boardengine/originreconcile_integration_test.go:51-57`, `:77-83`; the grep of helper users across `internal/boardengine/*_test.go`.

## Tool calls

I created no throwaway repository.

1. Grepped each scope package's `doc.go` for file and test names: the manifest held no doc.go text.
2. Read `boardtest/doc.go`, checked build-tag headers and listed the `cmd/lym` tier scans: their rules were not in context.
3. Read the rule headers of `tiertags_test.go` and `tierpurity_test.go`: needed for the tier rules.
4. Grepped users of `newRig`, `newHookRig` and `addHub` outside `cli_test.go`, users of the owner-fixture helpers, the location of `newTestBoard`, and the package and tiers of `store_test.go` and `board_test.go`: needed for the card-order and tier checks.
5. Read `originreconcile_integration_test.go:40-85` and grepped the users of its helpers: needed to check card 7's move claim.
