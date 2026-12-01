```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, I name the test row that pins it, or none.

**Behaviour → pinning test**

- **Registration validation** (key 0, -1, a name, a leading zero, unknown window, threshold 0 or 101; refused in tracked layers) → `TestLoadConfig` accountRows, `config_test.go`.
- **Registered accounts load in ascending number with derived directories** → `TestLoadConfig` "a machine-layer registration loads in ascending number…".
- **Retired keys read as absent and warn once, one `--unset` per key held, set succeeds beside them** → `TestLoadConfig` retiredRows.
  - A second warning for a different key set in the same file → none (NIT).
- **Launch resolution:**
  - Export a registered number → `TestPrepare_ExportsTheResolvedAccount` "AnEntryNamingARegisteredNumberIsExported".
  - Unset on a symlink to the default directory → "ANumberedDirectoryOnTheDefaultDirectoryUnsetsIt".
  - No entry, an unregistered number, an old name, an empty hub and retired keys all go to `default` → the matching rows.
  - Env-module directory → "TheRecordNamesTheRegisteredNumberOfTheEnvModulesDirectory" and "AnEnvModuleDirectoryNoAccountNamesShowsDefault".
  - Invalid registration is refused before any artifact → "AnInvalidRegistrationRefusesBeforeAnyArtifact".
- **Every session gets the status line** → `TestPrepare_ExportsTheResolvedAccount` (unconditional assert) and `TestOpenLaunch` account rows.
- **The pick:**
  - Every window weighed → "AHighFiveHourWindowLosesToAModerateSevenDayWindow" and its mirror.
  - Unread counts as 0 → "AnUnreadAccountCountsAsUnused".
  - Ties go to the lower number → "ATieGoesToTheLowerNumber" and "TwoUnreadAccountsTieToTheLowerNumber".
  - An expired reading counts as unused → "AReadingWhoseResetPassedCountsAsUnused".
  - Blocked or at threshold is passed over → the "ABlocked…" and "AWindowAtItsThreshold…" rows.
  - Fallback takes the earliest block end; with fallback off it takes nothing → `TestPickAccount` fallback rows.
  - Exclude, no login, darwin directory check → `TestPickAccount` rows and its darwin subtest.
- **PickAccount at creation:**
  - No registration, unnamed worktree, prime picked, fallback, drop/keep entries, newer entry kept, keepEntry, no login removes the entry → `TestClaude_PickAccount` rows.
- **SwitchAccount:**
  - Block plus move, no stated reset, later block kept, none eligible, no entry, one switch for two sessions → `TestClaude_SwitchAccount` rows.
  - Unknown directory → "ALaunchedDirectoryNoAccountNamesRecordsNothing".
  - Default launch → "ADefaultLaunchRecordsTheLimitAndReportsFalse".
  - One registered number → "OneRegisteredNumberRecordsTheLimitAndReportsFalse".
  - Launched under a number that is no longer registered → none (NIT).
- **RecordStatusLine (D13):**
  - `account2: [5h: 1%] [7d: 0%]`, `default: [5h: 3%]`, `account1` alone → `TestClaude_RecordStatusLine` rows.
  - `default` in a hub registering none, refusal of an unregistered number or a name, dropped windows, blocked-until kept → its other rows.
- **SetAccount and ShowAccounts** → `TestClaude_SetAccount` rows and its ShowAccounts subtest.
- **Transcript search:**
  - Registered directories plus `~/.claude` → `TestLocateSessions` "a registered number's sessions and the default directory's are found".
  - The entry's number after it left the registration → "…searched after it left the registration".
  - A failed load → "a machine layer whose registration fails to load…".
  - A legacy `account.json` `config_dir` → none (not implemented; a scope matter for the scope lens).
- **Account file keeps unknown keys** → `TestMergeUsage` (`accountstore_test.go`).
- **Board `account` field:**
  - Upsert and promote store `default`, `auto`, `2` and a JSON `2`; refuse 0, -1, `two` and an unregistered 3; accept 3 from another machine → `stepAccount`.
  - Beam project refusal, `beam.account` refused in run_settings and in a profile, task-session refusal through both verbs, the Worktree-Create notice → `stepAccount`.
  - All of these run only under `TestCLI`, which is tier 1.
- **Promotion keeps or replaces the account; a task refuses another account** → `TestPromote` (tier 0).
- **Beam flag refuses a project holding an account** → `TestWriteOwners_BeamFlagOverAnAccount` (tier 0).
  - The `run_settings` branch → none. It is unreachable, since `checkProjectFields` refuses run_settings on a project (NIT).
- **Replay merge keeps `account`** → `TestFabricReplay` "ACommitThatSetsOnlyAnAccountLandsOnAMovedOrigin" (tier 0).
- **Account is no scope change under the run lock** → only indirectly, through the tier-1 `stepAccount` notice row. No `runlock_test` row.
- **`EntryOwnedElsewhere`:**
  - New entry with the prime owned elsewhere → `stepAccount` "another machine's write…".
  - New entry with the owner here → the other `stepAccount` rows.
  - A stored entry owned elsewhere → none.
  - A new entry under a project owned elsewhere → none.
- **`accountText`** non-whole JSON number (1.5) or non-text, non-number type → none.
- **`CheckAccountNumber`'s way forward `--set 'registered_accounts.&lt;n&gt;={}'`** → none. No test runs that set, which adds a new entry to the open map.
- **Loosened checks:** none found. The removed assertions all cover retired behaviour: weights, counters and pins.

**Findings**

1. **MEDIUM**, class design. `internal/boardcli/account_test.go` `stepAccount`.
   - The D1 acceptance criterion asks for a tier-0 `boardcli` test. These cases run only inside `TestCLI`, which is `tiergate.Require(t, 1)` (`internal/boardcli/cli_test.go:109`): store, refuse with ways forward, owner-machine registration check, `beam.account` in run_settings and in a profile, task-session refusal, and the Worktree-Create notice.
   - No tier-0 test pins `boardengine.CheckAccount`, the beam-project account refusal in `checkProjectFields`, or `runprofile.RefuseAccountSetting`. A grep for "account" in the runprofile and configreg test files finds only the configreg key classification (`configreg_test.go:229,280`).
2. **LOW**, class design. `internal/boardengine/runlock.go:212`. "An account change is no scope change on a run-held entry" has no row in `runlock_test.go`, which pins the same rule for profile (`runlock_test.go:114`). It is covered only indirectly by a tier-1 CLI row.
3. **LOW**, class design. `internal/boardengine/owners.go` `EntryOwnedElsewhere`. Two of its owner sources have no test row: a stored entry owned by another machine, and a new entry whose payload names a project owned elsewhere. `stepAccount` drives only the prime-owner path (`account_test.go:127-135`).
4. **LOW**, class design. `internal/boardcli/runsettings.go` `accountText`. Its refusals of a non-whole JSON number and of a value that is neither text nor a number have no row; `stepAccount` refusals cover only text and whole numbers.
5. **LOW**, class design. `internal/shuttleengine/claudeengine/accountverbs.go` `CheckAccountNumber`.
   - No test drives the way forward it names, `lym config claude --layer machine --set 'registered_accounts.&lt;n&gt;={}'`.
   - The nearest test empties a whole open map with `{}` (`internal/yamlengine/layers_test.go:172`); it does not add a new keyed entry under a shaped open map.
6. **NIT**, class design. `accountswitch.go` `SwitchAccount`. A launch under a number no longer registered still records the block and picks among the registered numbers; no row pins that.
7. **NIT**, class design. `accountconfig.go` `warnRetiredAccountKeys`. "Once per file and key set" is pinned only for a repeated identical set. That the same file warns again after its key set changes is not pinned.
8. **NIT**, class design. `ownerset.go` `refuseBeamFlagOverEntrySettings`. The `run_settings` branch has no row, and the store cannot reach it today: `task.go` `checkProjectFields` refuses run_settings on a project.

Tool calls:
1. Grepped the tiers of `TestPromote` and `TestFabricReplay`, the run-lock rows, the account tests in runprofile and configreg, the `{}` set tests and the `CheckAccount` tests. The manifest had the diffs but not these test files' tiers or rows.
2. Read the `runlock_test.go` rows (lines 60–125) to see whether an account row exists beside the profile row. The manifest lacked that file.
