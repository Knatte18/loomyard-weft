```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each behaviour the diff adds or changes, find the test that pins it.

**Behaviour → test that pins it**

1. `checkTaskSetting` takes `default`, `auto`, YAML int `3` and text `"3"`, and refuses `0` and `x`: `TestLoadConfig` rows in `internal/dobbyengine/config_test.go:60-65`. Pinned. No row for text `"03"` or `"0"`; the `strconv.Itoa(number)==typed` guard is unpinned (see F5).
2. The default-layer `beam.yaml` refuses `beam.account`: `TestDispatchLayers` row "default layer refuses beam.account…" in `internal/configcli/configcli_test.go:1673`. Pinned.
3. `LookupAccount` skips the task's own worktree and local files, takes the beam, then the prime, then the template, and names the place: `TestLookupAccount` in `internal/dobbyengine/tasksetting_test.go:176-266`. Pinned.
4. `EngineWorktree.Account` for the prime, a task (reads the prime over its own file) and both kinds of beam: `TestEngineWorktree` in `internal/hubgeom/engineworktree_integration_test.go:185-188`. Pinned. The error paths of `worktreeAccount` (prime not placed, chain unread) have no row; that was a LOW candidate, not raised.
5. A launch on `default` unsets `CLAUDE_CONFIG_DIR` even when `env.vars` sets it; `2` exports the expanded directory; a number linked to the default directory unsets: `TestPrepare_ExportsTheResolvedAccount` rows in `accountenv_test.go:200-215`, and `TestOpenLaunch` in `command_test.go`. Pinned.
6. Row settled at launch (D5 and D6 cases): `TestPrepare_SettlesTheRowAtLaunch` in `accountrow_test.go:351-397`. Pinned:
   - task with no row, beside the old `worktrees` map
   - `auto` pick
   - no setting resolves to `default`
   - task keeps its row
   - unusable row counts as none
   - fixed row on a dropped number refused
   - `auto` row on a dropped number re-picked
   - no login refused, naming the directory
   - unlisted number refused
   - `auto` with no login refused
   - unknown form refused
   - prime rewrites a fixed row
   - prime keeps an `auto` row
   - prime re-picks
   - prime refuses, naming `beam.account`
   - beam follows its setting

   Gap: the prime or a beam whose held `auto` row is on a registered number with no login (`resolveSetting`'s `checkLogin` in the `auto` branch, `accountrow.go:143`). No row (see F3).
7. A refused launch writes nothing: same test, rows compared to the seeded ones. Pinned.
8. `PickAccount` modes (`rowKeep`, `rowFresh`), its refusal and a setting error: `TestClaude_PickAccount`, `accountkeeper_test.go:532-594`. Pinned.
9. `DropAccount`: `TestClaude_DropAccount`. Pinned.
10. `SwitchAccount`, in `accountswitch_test.go:146-244`. Pinned:
    - `auto` row switches
    - fixed row records the block, no write, false
    - default row records the block
    - no row records the block, false
    - unknown recorded form blocks nothing and switches from the row's own account
    - one registered number: no switch
    - two sessions make one switch

    The "best" other number among several candidates is not distinguished, since the rig registers only two accounts. An unusable `auto` row reporting false has no row (see F4).
11. `SetAccount`: `TestClaude_SetAccount`, `accountverbs_test.go:415-430`. Pinned:
    - number, `default` and `auto` written
    - unlisted number refused
    - no login refused, naming the directory
    - name refused
    - leading zero refused
    - prime refused
    - beam refused
    - engine told no worktree refused
12. `account set` refuses a strand carrying a slug: `TestCommand/SetRefusesASessionOfATaskRun` in `cli_test.go:126`. Pinned. The pass branch for a strand with no slug (the prime orch, `ly:orch`) has no row (see F2).
13. `ShowAccounts` prints the row and setting lines, and "no row": `TestClaude_ShowAccounts`. Pinned. The "does not resolve" line (`accountverbs.go`, the `told, err` branch) has no row (see F2).
14. The row readers write nothing and read no row as `default`: `TestClaude_ReadersOfTheRowWriteNothing`. Pinned.
15. The old `worktrees` and `picked` keys are kept: the `accountstore_test.go` subtest and the `accountrow_test` raw check. Pinned.
16. The status line records `default`, including in a hub that registers none: the existing `TestClaude_RecordStatusLine` rows ("TheDefaultAccountIsRecordedInAHubRegisteringNone", "ANumberedAccountShowsBothWindows"), and the `accountenv` `wantStatusLine` rows. Pinned.
17. The transcript is carried after `set`: `TestClaude_CarryTranscriptReadsTheRowSetAccountWrote`. It duplicates existing coverage (see F1).

**Findings**

- **F1.** LOW, consistency. `internal/shuttleengine/claudeengine/accountverbs_test.go`, `TestClaude_CarryTranscriptReadsTheRowSetAccountWrote`. A new test that duplicates existing coverage:
  - `TestClaude_SetAccount/ARegisteredNumberIsWritten` already pins that `SetAccount` writes row `{2,2}`.
  - `TestClaude_CarryTranscript` (`resume_test.go:261` and `:274`, seeded with row `{2,2}`) already pins that `CarryTranscript` copies into the row's account directory.

  It also drives no launch, so it does not stand for D10's "next launch after set copies the transcript". Fix: drop it, or make it drive a launch, for example a `Prepare`/resume after `set`.
- **F2.** LOW, design. `internal/claudecli/cli.go` `refuseRunSession` and `claudeengine/accountverbs.go` `ShowAccounts`. Two added branches have no test row:
  - a strand name with no slug (the prime orch) passes the `set` refusal;
  - `ShowAccounts` prints "beam.account does not resolve: …" when `Worktree.Account` errors.

  Evidence: `cli_test.go:117,126-143` sets only `""` and a slugged strand; `accountverbs_test.go`'s `TestClaude_ShowAccounts` has no erroring `Account`.
- **F3.** LOW, design. `internal/shuttleengine/claudeengine/accountrow.go:140-145` (the `auto` branch of `resolveSetting`, keep and `checkLogin`). No row covers a prime or beam whose held `auto` row is on a registered number with no login. That launch is refused, naming the directory; the summary records it as a design decision. `TestPrepare_SettlesTheRowAtLaunch`'s "no login" row is task-kind and goes through `checkHeldRow` instead.
- **F4.** NIT, design. `internal/shuttleengine/claudeengine/accountswitch.go`, the `!row.usable()` guard. No row pins that an unusable `auto` row (for example `{auto, default}`) reports false without writing. `accountswitch_test.go` seeds only usable rows.
- **F5.** NIT, design. `internal/dobbyengine/config.go:43`, the canonical-decimal guard on text. No row refuses text `"03"` or `"-1"`; `config_test.go:60-65` covers only `0` and `x`.

**Loosened checks:** none found. The removed rows in `accountenv_test`, `accountkeeper_test`, `accountswitch_test` and `engineworktree_integration_test` pin behaviour that D5, D7 and D9 deliberately replace or remove: env-module passthrough, `Names` and the prune, the switch with no entry, the pick-race timestamp. They were not loosened.

Tool calls:
1. Grepped `TestClaude_RecordStatusLine` rows and `TestClaude_CarryTranscript`, because the manifest did not hold these unchanged tests, which I needed for D7's status-line coverage and the redundancy claim in F1.
