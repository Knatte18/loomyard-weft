```yaml
lens: code-affected-set
outcome: reported
```

**Lens: code-affected-set.** For each change the diff makes, I traced what reads, calls or describes it outside the changed lines.

**Change list**

1. **`windoworder.go`: the `shellCheckFailedOption` set and unset now target `=<name>:`.**
   - Reader: `sessionWindowFormat` at `windoworder.go:48`, where `#{@lym_shell_check_failed}` is read through `list-windows`. Covered.
   - Docs: `doc.go`'s session-targeting paragraph gains a line. Covered.
   - Other production `set-option` calls on the bare `exactSessionTarget`: a grep found none. Covered.
   - Tests:
     - the tier0 `TestEnsureShellWindow` matches on the option name alone, so the target is free to change;
     - `TestEnsureShellWindow_ASucceedingCheckClosesAnOpenFailureEpisode` uses the new form.
   - Rule docs: no `docs/` or `pattern/` file names the target form. Covered.
2. **`faketmux_test.go` header: what `fakeTmux` still serves.**
   - The fake's users are the kept tier0 cases and `recordTmuxCalls`. Covered.
   - The stand-in inventory (`docs/research/no-fake-other-modules.md`) does not list `fakeTmux`, so nothing there to update. Covered.
3. **Tests moved from tier0 files into `*_integration_test.go` files.**
   - References to removed test names, by grep: the new tier2 names match; nothing else in code refers to a removed name. Covered.
   - Headers of the destination and source files: several are left stale or incomplete (Finding 1).
   - `docs/benchmarks/test-redundancy.md` "Kept" list still names `TestReapSession_CallOrdering`, `TestReapSessionPanes`, `TestProbeCapabilityLocked_GoesThroughTheSocketScopedTmuxCmd` and `TestRepairNames_PaneTitle`. It is a generated measurement report, which the prose rule exempts, so this is not a finding.
4. **New fixtures `newSharedServerEngine`, `newOwnServerEngine` and `recordTmuxCalls`.**
   - PATTERN-test-isolation:
     - `PackageServer` users kill no server;
     - tests that kill a server or assert the whole session set use `tmuxkit.Socket`, `newIntegrationEngine` (registered through `KillOnCleanup` at `mouse_boot_integration_test.go:61`) or `newOwnServerEngine` (`KillOnCleanup`);
     - reed boots register before `Up`.
   - Covered.
5. **Tier rules (PATTERN-test-speed).**
   - New tier2 functions sit only in tier2 files.
   - `realtmux_helper_test.go` is a support file.
   - The build constraints are platform-only.
   - Covered.
6. **Commit messages and departures.**
   - No `Pattern-Departure:` or `Loosened-Check:` trailers.
   - No `Root-Cause:` trailer is required, since the answer key does not ask for a bug fix.
   - The change description claims commits name the covering tests of deleted cases; they do not (Finding 2).
7. **Declared PATTERN changes.** The directive declares none. Nothing to check.

**Findings**

1. **LOW, consistency**
   - Location: `internal/reedengine/remotecontrol_integration_test.go:3`.
   - Summary: test-file headers were not updated for the tests the diff moved in or out.
   - Evidence, header lines as read:
     - `remotecontrol_integration_test.go`: "drives ClientAgentPane … with two clients in two sessions". It now also holds the mark-read rows, `markPaneRemoteControlOnVia` and `MarkRemoteControlOn`.
     - `tmuxconf_integration_test.go`: names only what `reed.tmux_conf` can change. It now also pins `serverIdentityLocked` and `guardBootSessionLocked`.
     - `follow_integration_test.go` and `ownwindow_integration_test.go`: "One cold session serves every step" / "with one cold session for every step". The new `TestFollowSession_SelectsFromTheWindowMarks` and `TestJoinGroupWindowLocked_…` use a fresh shared-server session per test or row.
     - `serverconfig_integration_test.go`: does not mention the `newOwnServerEngine` fixture that other files now share, or the probe call-order test.
     - `strand_test.go`: "Their cases, at the end of this file, drive that half [pane targeting] through TmuxCmd's execHook". The resolve and remove cases moved to `strand_integration_test.go`.
     - `selvagepane_test.go`: "cover … the create and heal path". The create-path test moved to `selvagepane_integration_test.go`.
     - `spawn_test.go`: "The composed behavior against a real tmux is covered by the smoke tests". The reap-order and status cases now live in `spawn_integration_test.go`.
2. **LOW, consistency**
   - Location: `_lym/landing/summary.md:24`.
   - Summary: the description says "each such deletion names its covering test in its commit", but the commit messages do not.
   - Evidence: `git log` bodies of `f42d30a9c` ("Cases an existing tier2 test already pins are dropped") and `1ea67aa1c` ("Cases already pinned by an existing tier2 test are dropped") name no covering test.

Outside this lens: moving `TestRepairNames_PaneTitle` to `TestRepairNames_OnRealPanes` dropped the "reed: repaired pane title" log-line assertion, and no other test I saw holds it. That belongs to the code-tests lens.

No throwaway repositories created.

Tool calls:
1. Grep of the repo for removed and moved test names: the manifest did not cover references outside the diff.
2. `newIntegrationEngine` tail, `newHubEngine` head, `shellCheckFailedOption` readers, the inventory doc, and target-form mentions in the docs: key registration and the option's readers were outside the manifest.
3. Headers of the test files the diff edits without touching their header: those lines were not in the diff pieces.
