```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds, I name the test that pins it, and I flag narrow or tautological tests.

**Per critical behaviour, the test that pins it**

- **Registry seeds once from the `~/.claude-account<n>` directories when no record exists, skipping one that resolves to `~/.claude`:** `TestClaude_AccountRegistry` rows `AnAbsentRecordSeedsFromTheAccountDirectoriesPresent` and `AnAccountDirectoryLinkedToTheDefaultDirectoryIsNotSeeded` (`accountregistry_test.go`, diff 017 lines 68–85).
- **A present empty record seeds nothing:** `TestClaude_AccountRegistry/APresentEmptyRecordSeedsNothing`. The re-read after every row deletes the account directories, so it shows the numbers come from the record alone (diff 017 lines 86–92, 212–223).
- **Register never replaces an existing directory or entry, which guards against data loss:** `TestClaude_AccountRegistry/RegisterAddsTheNumberAndLeavesAnExistingDirectoryUntouched`.
- **Register creates a missing directory with mode 0700, links only the shared entries `~/.claude` holds, and refuses a number whose directory resolves to `~/.claude`:** rows `RegisterCreatesAMissingDirectoryAndLinksEverySharedEntry`, `RegisterLinksOnlyTheSharedEntriesTheDefaultDirectoryHolds` and `RegisterRefusesANumberWhoseDirectoryIsTheDefaultDirectory`.
- **Unregister removes the number and leaves the directory and its login:** row `UnregisterRemovesTheNumberAndLeavesItsDirectory`.
- **Retired-list migration writes the registry, merges with numbers already registered, removes `accounts` and `account_pins`, seeds no usage, and runs with no account directory:** `TestClaude_MigratesTheRetiredAccounts` (diff 016 lines 46–69, 98–111).
- **`claude.registered_accounts` in the machine file loads as absent with the `--unset` warning:** the `TestLoadConfig` retired row "the per-hub registration with its thresholds" (diff 018 line 119). The warning must name the machine file, so this row also pins the `HasMachineLayer` change; without the machine layer no warning appears.
- **A `default` row reads as no row:** `TestPrepare_SettlesTheRowAtLaunch/ADefaultRowReadsAsNoRowSoATaskResolvesItsSetting` and `TestClaude_ReadersOfTheRowWriteNothing/ADefaultRowReadsAsNoRowAndIsNotRewritten` (diff 017 lines 408, 484).
- **A status line on `default` writes no usage record:** `TestClaude_RecordStatusLine` rows `TheDefaultAccountShowsItsWindowAndWritesNoRecord` and `TheDefaultAccountShowsItsWindowOnAMachineRegisteringNone`. With `wantWindows` nil, the body stats the record and requires it absent (`accountverbs_test.go`, read lines 112–117).
- **The pick no longer passes an account over at a threshold:** `TestPickAccount/AnAccountWithEveryWindowUsedIsStillTakenWhenNoUsageLimitBlocksIt` (diff 016 line 337).
- **An unregistered number refuses a launch before any artifact:** `TestPrepare_ExportsTheResolvedAccount/ANumberSettingThatIsNotRegisteredRefusesBeforeAnyArtifact`.
- **`lym claude login` exports the account's directory on an account with no login, `run` refuses it, and with no account on a non-terminal stdin both refuse with no session started:** `TestOperatorVerbs_RegisterLoginAndRunOnAnAccount`, tier 1 (diff 005 lines 641–665).
- **`lym-account-<n>` in each platform's form running `lym claude login <n>`:** `TestAdd_WritesLaunchersRunningMachineStart` in its Freedesktop, WindowsWSL and NativeWindows rows (diff 009).
- **Account launchers never count as hubs and never keep the all-hubs launcher:** `TestAddRemove_KeepTheAllHubsLauncherWhileAnyHubHasOne` (diff 009 lines 217–224).
- **Machine start adds a missing account launcher, rewrites a stale one, removes an unregistered one and leaves hub launchers alone:** `TestStart_KeepsTheDesktopLaunchers`, both rows (diff 013 lines 206–268).

**Narrow tests a broad one could hold:** none. Every new case is a row or an assertion in an existing table, or in one new broad test (`TestClaude_AccountRegistry`, `TestOperatorVerbs_RegisterLoginAndRunOnAnAccount`).

**Findings**

1. **LOW · consistency · `internal/shuttleengine/claudeengine/config_test.go`, the retired-rows subtest.**
   The "retired keys read as absent" rows take their expected Config from a second call of `LoadConfig`, the code under test, over the template (`wantCfg, err := LoadConfig(configengine.Dirs{Anchor: t.TempDir()})`). They should compare against the literal template Config that `TestLoadConfig` already declares.
   - The comparison is relational, so it does not pass by construction.
   - Its expected value still comes from the code under test, which the rubric's test-economy rule names; a fault shared by both loads cancels out.
   - Evidence: diff 018 lines 131–138, and the literal want struct in the same test at diff 018 lines 27–34.

No throwaway repositories created.
Tool calls: none; the inherited context held every test file and hunk this lens needed.
