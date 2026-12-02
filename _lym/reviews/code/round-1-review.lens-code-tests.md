```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour, find the test that pins it.

**Critical behaviours and the tests that pin them**
1. Every launch, a no-worktree launch included, exports a registered numbered account's directory, and unsets the variable only for a directory that resolves to `~/.claude`.
   Pinned by `TestPrepare_ExportsTheResolvedAccount` (accountenv_test.go:258–283), `TestOpenLaunch` (command_test.go:476–492, 514–517) and `TestPrepare_WritesArtifactsAndReturnsConsistentLaunch` (settings_test.go:986–990).
2. A launch with no logged-in registered account is refused, naming `lym claude account register` and `lym claude login`.
   Pinned by `TestPrepare_ExportsTheResolvedAccount` rows `AnEngineToldNoWorktreeWithNoLoggedInAccountIsRefused…` and `TheRetiredAccountKeysReadAsAbsent…` (accountenv_test.go:269–275), and by `TestPrepare_SettlesTheRowAtLaunch` row `AutoWithNoAccountHoldingALoginIsRefused` (accountrow_test.go:522).
3. A letter on an unregistered number refuses before any artifact is written, naming register and `claude.account_numbers`.
   Pinned by accountenv_test.go:289–295, accountrow_test.go:505–506 and 521, and accountverbs_test.go:388–389.
4. The row's pick record {letter, number} is written into the account file by pick, set, settle and switch.
   Pinned by `TestClaude_PickAccount` (accountkeeper_test.go:383–413), `TestClaude_SetAccount` (accountverbs_test.go:371–383), `TestPrepare_SettlesTheRowAtLaunch` (accountrow_test.go:485–557 plus the account.json letter check at 567) and `TestClaude_SwitchAccount` (accountswitch_test.go:29–36 and 276).
5. A row an older build wrote (`default`, a number as its value, or no letter) reads as no row and is not rewritten by a reader.
   Pinned by accountrow_test.go:493–494 and 578, and accountswitch_test.go:46–68.
6. `default` reads as `auto`, and a legacy number reads as its letter.
   Pinned by accountletters_test.go:57 and 66, accountrow_test.go:486 and 489, accountverbs_test.go:372–377, and tasksetting_test.go:131–146.
7. A legacy number counts as listed while the hub's list lacks its letter, across a real launch.
   **None.** Only `ResolveAccount` is pinned, at accountletters_test.go:66 (`ALegacyNumberReadsAsItsLetterEvenWhenTheListLacksIt`). No test drives that case through a launch or the held-row re-resolution with a list set.
8. A number above 26 is refused, naming the letter list.
   Pinned by accountletters_test.go:69, task_test.go:328, config_test.go (dobbyengine) at line 56, tasksetting_test.go:172 and account_test.go:45.
9. A letter written as a letter that a set list lacks is refused.
   Pinned at the engine by accountletters_test.go:68. No board-write row exercises it with a list set; that single refusal is not critical, so no finding.
10. A hub worktree's own file that sets `claude.account_letters` is refused.
    Pinned by `TestLoadConfig` `letterLayers` (claudeengine config_test.go:206–243).
11. A hub-wide write of the list is refused while a board entry or `beam.yaml` names a letter it lacks, naming the place, and the file is put back.
    **Comparison only.** `TestCheckNamedLetters` (hubgeom accountletters_test.go:144–174) pins `checkNamedLetters` with places supplied by hand. Nothing tests `namedAccountLetters`, `checkAccountLetterList` or the `checkHubModule` wiring with its put-back; a grep for `account_letters|HubConfigChecks|checkAccountLetterList` in test files finds nothing in configcli or hubgeom beyond that helper.
12. The machine map moves a letter; two letters can sit on one number; a letter left out of the map takes its position.
    Pinned by accountletters_test.go:59–65 and accountenv_test.go:285–291.

**Findings**

- **MEDIUM**, design, `internal/shuttleengine/claudeengine/accountletters_test.go:66`
  - Summary: the "legacy number counts as listed" rule (D1) has no test through a real launch. The one row calls `ResolveAccount` directly, so it misses two paths:
    - `dobbyengine.checkTaskSetting` answers a legacy `2` as `B` (dobbyengine/config.go:32–33 in the diff; tasksetting_test.go:131–133).
    - `decideRow` re-resolves a held task row from `held.Value`, which `resolveSetting` wrote as the letter (accountrow.go:277 and 355 in the diff).
    
    So a launch on a hub whose list is `[A]`, with a setting of `2`, would be refused, and no test would fail.
  - Evidence: accountrow.go:277 and 355, dobbyengine/config.go:29–33, accountletters_test.go:66.
  - Fix: add a row to `TestPrepare_SettlesTheRowAtLaunch` with a list of `[A]` and a setting of `2`. Launch twice and assert the row `{Value B, Letter B, Account 2}` both times, once the code is fixed.
- **MEDIUM**, design, `internal/hubgeom/accountletters.go:43`
  - Summary: the list-write refusal is tested only through the pure comparison (`TestCheckNamedLetters`). Three things stay untested:
    - collecting letters from board entries and from the prime's and beams' `beam.yaml` (`namedAccountLetters`);
    - the keeper reading the list (`checkAccountLetterList`);
    - `configcli` putting the file back.
    
    The acceptance criterion asks for "setting a list that lacks a letter a board entry's `account` field names is refused, naming the entry". If the board read or the configcli wiring broke, a list write would strand stored letters, and no test would catch it.
  - Evidence: hubgeom/accountletters.go:43–124, accountletters_test.go:144–174, configcli/hubwide.go:388–402, and the grep result above.
  - Fix: one hubgeom test of `namedAccountLetters` over a board.json fixture holding a letter entry and a legacy-number entry, asserting that only the letter is named with its entry place. Calling `checkAccountLetterList` end to end at tier1 would also do.
- **LOW**, consistency, `internal/shuttleengine/claudeengine/accountletters_test.go:107–144`
  - Summary: `TestClaude_HubLetters` is a narrow test that `TestClaude_ResolveAccount_ReadsEveryFormOfTheSetting` could hold. Its `auto` assertion repeats `AutoTakesItsCandidatesFromTheHubsList` and `AutoTakesTheFirstLoggedInAccount…` (lines 56–58). Only the `HubLetters()` return value is new.
  - Fix: add `registered` and `wantLetters`/`wantListed` fields to the broad table, move the three rows there, and drop the separate test.

Tool calls:
1. Grep of test files for `account_letters`, `HubConfigChecks`, `checkAccountLetterList` and `account_numbers` outside claudeengine. The manifest had not established whether any configcli or hubgeom test drives the list-write check end to end.
