```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I traced what calls, reads, asserts or describes it, and checked whether the diff leaves any of that wrong.

**Change → affected set, covered or not**

- **`ReserveLaunchRoom(spec, expected)` signature** (`internal/shuttleengine/accountroom.go:36`): the only implementer is `claudeengine/launchroom.go:64`; the test fake is `accountroom_test.go:31`; the only caller is `waitForAccountRoom` at `accountroom.go:114`; the tests in `launchroom_test.go` were updated. Covered.
- **`UsageRecorder(l, historyPath, readers)` signature plus the new `SetLaunchEstimate` / `LaunchEstimator`**: the callers are `battencli/drive.go:582`, `battencli/wire.go:1391`, `gatecli/cardfixer.go:145`, `loomcli/looparm.go:207`, `loomcli/wiring.go:757` and `shedadapters/sessionusage_test.go:209`. All of them pass `hubgeom.UsageHistoryPath` and set the estimate. Covered.
- **`admitAndReserve(..., expected, ...)`**: called from `accountreserve.go:54` with 0 and from `launchroom.go:97` with the expected time. Covered.
- **New never-tracked file `&lt;Bolt&gt;/.lym/usage/session-history.json`**:
  - `pattern/PATTERN-lym-files.md:28` lists it as a cache. Covered.
  - `lymdirs.UsageDirName` documents its second use. Covered.
  - The path is built from `fabriclayout.HubScratchDir`, so `.lym` is named only through `lymdirs`. Covered.
  - Its lock sits beside it as `path+".lock"`. The lock rule targets tracked files and Bolt-tracked files, so a lock beside a `.lym` cache is allowed. Covered.
- **Admission behaviour (a known expected time adds a fit check that can also refuse on the seven-day window)**:
  - `docs/reference/claude-accounts.md` gained the new paragraph, but its `### Admission` text at lines 136–139 was not updated. Not covered: finding 1.
  - The key comment for `five_hour_target` in `internal/shuttleengine/claudeengine/template.yaml:24` was not updated. Not covered: finding 2.
  - `docs/overview.md:535` only lists the pacing keys, so it stays correct. Covered.
  - The overview's wait line in `battencli/overviewaccounts.go:50` shows `Reason`, which now carries the fit refusal. Covered.
  - The doc comments of `refusal()` in `forecast.go` describe `refusal` alone, which did not change. Covered.
- **Declared PATTERN changes**: the directive declares none, so there is nothing to check.
- **Commit messages and departures** (`git log` over the range): one commit, "Bench input: spawn-fits-window round-1 code", with no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. No trailer to judge.

**Findings**

1. **MEDIUM, consistency.** `docs/reference/claude-accounts.md:136-139` still says the five-hour target "bounds the forecast over the horizon only" and "The seven-day forecast refuses no session". With a known expected time, the added lines 199–203 now bound the five-hour window to the session's end and let the seven-day forecast refuse. The new paragraph contradicts the Admission section above it, and the diff leaves that section unchanged.
   - Evidence: `docs/reference/claude-accounts.md:136-139` against lines 199–203, and `internal/shuttleengine/claudeengine/forecast.go` `fitRefusal`.

2. **MEDIUM, consistency.** The key comment for `five_hour_target` in `internal/shuttleengine/claudeengine/template.yaml:24` still says the target "bounds the forecast over claude.pacing.horizon only" and "the seven-day forecast refuses no session". The diff now also applies `pacing.fiveHourTarget` to the forecast to the expected session end, and a seven-day limit refusal can now happen. The comment that describes this setting is now stale.
   - Evidence: `template.yaml:24`; `forecast.go` `fitRefusal`, which uses `pacing.fiveHourTarget` and `usageLimitPercentage`.

**Tool calls**
- grep for docs and code naming `LaunchRoomKeeper`, `ReserveLaunchRoom`, account-room waits and `five_hour_target`: my context held no list of the docs that describe the changed behaviour.
- grep for the admission statements in `claude-accounts.md`: I had read only the diff hunk, not the surrounding Admission section.
- sed on `claude-accounts.md` lines 132–140, plus grep of `template.yaml`, `overview.md`, `pacing.go` and `overviewaccounts.go`: to confirm the exact stale wording and the other places the setting is described.

I created no throwaway repository.
