```yaml
lens: code-tests
outcome: reported
```

The code-tests lens found 3 LOW findings: one changed behaviour has no test, one new test duplicates existing coverage, and one migration branch is uncovered. No test exists for the `gate.farm` board re-render either, but I list that gap rather than file it, because it adds nothing to a gap that already exists.

**Behaviours and the test row that pins each**

- Migration registers each numbered `~/.claude-account<n>` of positive weight with its windows, seeds its usage and block, and removes both retired keys: `TestClaude_MigratesTheRetiredAccounts/ANumberedDirectoryRegistersItsNumberWithItsWindowsAndUsage`.
- Migration skips an entry of weight 0 and a directory that is not numbered: the same row (account 3 and `~/.claude-work` are absent from `wantRegistered`).
- Migration leaves a file alone when it already registers an account, which also makes a second run a no-op: `.../AFileThatRegistersAnAccountIsLeftAsItIs`.
- Migration leaves a list that names no numbered directory, and its key: `.../AListNamingNoNumberedDirectoryIsLeftAsItIs`.
- `registrationValue` drops a window threshold outside 1–100: none.
- `numberedRetiredAccounts` keeps the first of two entries with one number, and accepts an absolute `config_dir`: none.
- `seedMigratedUsage` skips seeding with no account directory, or when the name is the number itself: none.
- `loadAccountConfig` logs a failed migration and loads anyway: none.
- Each call site switched to `loadAccountConfig` migrates (`Prepare`, `PickAccount`, `SwitchAccount`, `SetAccount`, `CheckAccountNumber`, `RecordStatusLine`): only `ShowAccounts` is driven. The others share the one helper, so I file no finding.
- Pick weighs headroom over time to reset (the operator's example): `TestPickAccount/LessHeadroomResettingSoonWinsOverMoreHeadroomResettingLate`, and `/TheSoonerResetWinsWhicheverNumberItHas`.
- Pick prefers more headroom at the same reset: `/MoreHeadroomWinsAtTheSameReset`.
- A window the account never reported counts as unlimited: `/AWindowTheAccountNeverReportedCountsAsUnlimited`. If it were counted as fresh, account 1 would win at 20 %/h.
- An account with no reading counts as fresh windows: `/AnUnreadAccountCountsAsFreshWindows`, and `/TwoUnreadAccountsTieToTheLowerNumber`.
- A threshold caps the headroom: `/AThresholdCapsTheHeadroom`.
- A reading whose reset has passed counts as a fresh window: `/AReadingWhoseResetPassedCountsAsAFreshWindow`.
- A tie goes to the lower number: `/ATieGoesToTheLowerNumber`.
- A reset under one minute away is judged over one minute (`minimumResetLead`): none.
- `nextAutoPick` gives three reasons:
  - headroom: `TestClaude_AccountOverview/EachRegisteredAccount...` (`NextReason`);
  - fallback: `TestClaude_ShowAccounts` first case, "every account is passed over…";
  - no login: `TestClaude_ShowAccounts` second case.
- `quotaExpiry.text`, in its reading, fresh and no-headroom forms: `TestClaude_AccountOverview`, `TestClaude_ShowAccounts`, and `TestExpiringQuota_Text`, which duplicates them.
- `ShowAccounts` prints each account's expiry text and a last "a new auto worktree gets" line: `TestClaude_ShowAccounts`, both cases.
- `ShowAccounts` prints no last line when no account is registered: none. This is a human-read report, so I file no finding.
- `AccountOverview` returns accounts, windows, `ReadAt`, `Next`, the reason and the retired `account_pins` warning: `TestClaude_AccountOverview/EachRegisteredAccountShowsItsWindowsAndAWarningNamesARetiredKey`.
- `AccountOverview` warns when no account is registered: `TestClaude_AccountOverview/NoRegisteredAccountIsAWarning`.
- `AccountOverview` warns when the retired `accounts` key is held: none directly. It goes through the same `retiredKeysHeld` as the pins key.
- `parseStatusLine` stamps `ReadAt`: `TestClaude_RecordStatusLine`, every written row (`stored()` now expects `ReadAt: now`).
- `mergeUsage` moves `ReadAt` forward on a same-reset reading that does not replace the stored window: **none**.
- `hubgeom.readHubSettings` reads the farm (`off`), and marks it unread when the gate config fails to read: `TestBeamModes` and `TestBeamModes_AFailedReadCostsItsOwnValue`.
- `farmText` "on" branches: none. Display text only, exempt.
- `hubgeom.readAccounts` passes the no-registration warning through: `TestBeamModes` and `TestBeamModes_AFailedReadCostsItsOwnValue`.
- `hubgeom.readAccounts` copies accounts, windows, `Next` and the reason, and marks the accounts unread on an `AccountOverview` error: none. It feeds only the README Settings rows, which is human-read output, so I file no finding.
- `BoardSettingKeys` gains `gate.farm`, so a `gate.farm` write re-renders the board: none. `touchesBoardSetting` had no test before this diff, so this adds nothing new; no finding.
- `boardengine` hub settings table rendering: exempt (human-read README).

**Findings**

1. **LOW · design · `internal/shuttleengine/claudeengine/accountstore.go:135`**
   - **Summary:** The new `mergeUsage` branch has no test. A same-reset reading that keeps the stored window still moves `ReadAt` forward.
   - **Evidence:**
     - `accountstore_test.go:33-38`: the `TestMergeUsage` rows build every window with `ReadAt` 0, so `TheSameResetWithALowerPercentageKeepsTheStoredWindow` passes whether or not the branch exists.
     - `accountverbs_test.go:60-100`: no `TestClaude_RecordStatusLine` row stores a window before the reading.
   - **Fix:** Add a `TestMergeUsage` row with stored `{60%, reset 100, read 10}` and read `{40%, reset 100, read 20}`. It should want `{60%, reset 100, read 20}`.

2. **LOW · consistency · `internal/shuttleengine/claudeengine/accountpick_test.go:161`**
   - **Summary:** `TestExpiringQuota_Text` is a per-helper test whose rows the public-surface tests already pin.
   - **Evidence:**
     - Row `AReadingAheadNamesItsHeadroomAndReset` expects "five_hour: 40% headroom, resets in 0h30m, 80.0%/h". That is the same string as `TestClaude_AccountOverview`'s `NextReason` (`accountverbs_test.go:208`).
     - Row `AWindowAtItsThresholdDiscardsNothing` expects "no headroom expires unused". `TestClaude_ShowAccounts`'s account1 line pins that string (`accountverbs_test.go:320`).
     - The fresh-window form is pinned by `TestClaude_ShowAccounts` (`accountverbs_test.go:323,368`).
   - **Fix:** Delete `TestExpiringQuota_Text`.

3. **LOW · design · `internal/shuttleengine/claudeengine/accountmigrate.go:274`**
   - **Summary:** No row checks that the migration drops a retired window threshold outside 1–100, or keeps only the first entry of a duplicated number.
   - **Evidence:** `accountmigrate_test.go:344-382`. The only windows in the list are `{five_hour: 80, seven_day: 95}`, both in range, and no number repeats.
   - **Fix:** Extend `retiredList`'s first entry with an out-of-range window, such as `seven_day: 0`, and add a second `~/.claude-account2` entry with other windows. Keep the expected registration `{five_hour: 80}` and the seeding from `work`.

**Tool calls**

1. Read `accountstore_test.go:1-50` and `accountverbs_test.go:60-110`: my context lacked the `TestMergeUsage` and `TestClaude_RecordStatusLine` rows, which I needed to check the `ReadAt` merge branch.
2. Grepped the configcli and hubgeom tests for `touchesBoardSetting` and farm, and accountverbs_test for a no-registration `ShowAccounts` row: my context lacked whether those tests exist.

I created no throwaway repositories.
