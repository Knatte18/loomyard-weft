```yaml
lens: existing-paths
outcome: reported
```

Lens existing-paths: I checked each decision against the code that already reads or writes the same state. Three findings are BLOCKING and four are MEDIUM.

**Findings**

- **BLOCKING (D9 with the usage-limit relaunch):** D9's "a resume stays on the account its run directory records" breaks the usage-limit account switch.
  - `SwitchAccount` in `internal/shuttleengine/claudeengine/accountswitch.go` moves an `auto` row to another account.
  - `shuttleengine/accountrelaunch.go` then relaunches the run with a resume under the new account. The exploration found that this relaunch calls `Prepare` (`accountrelaunch.go:263`).
  - If a resume keeps its recorded account, the relaunch resumes on the blocked account.
  - D9 also says "today's usage-limit handling applies", but that handling is built on the row, and under D9 the row only records picks for display.
  - The record needs to say that a usage-limit relaunch is a resume that takes a fresh pick with the blocked account excluded. It also needs to say what `SwitchAccount`'s row write becomes.

- **BLOCKING (D12 with D9):** with the prime or a beam on `auto`, D12's beam-up check could relaunch a healthy orch on every beam-up.
  - D9 makes every fresh `auto` launch pick anew, and D12 relaunches the orch whenever its launched account "differs from the account the orch's setting resolves to now".
  - For `auto`, "resolves now" is a new forecast pick that can differ from the launch's pick on any reading. So every beam-up (`adoptcli`, `beamcli`, `loomcli/pawlwiring.go`, `holdcheck`) could relaunch an alive orch.
  - Today `resolveSetting` keeps an `auto` row's held account while it stays registered (`accountrow.go`). D9 removes that.
  - D12 should compare only against a fixed letter's number. For `auto` it should check that the launched account is still a registered, logged-in, unblocked account of a hub letter, and not `default`.

- **MEDIUM (D7 with sessions running across the upgrade):** the status line command is baked into each launch's settings when the session starts.
  - `claudeengine.go:291` (the `Prepare` path) and `command.go:510` (opened sessions) call `addStatusLine(statusLineCommand(lymPath, account))`.
  - Sessions running at the upgrade keep calling `lym claude statusline <n>` with no `--kind` or `--launch`. Sessions on the default login call `lym claude statusline default`.
  - The record does not say whether a call without those flags is still recorded as a reading (and as which kind), or how `default` is answered. `RecordStatusLine` today accepts `default`, and D1/D2 drop it. A refusal prints an error in the status bar of every pre-upgrade session.
  - Old resumed sessions keep their old settings file too: a resume replays the stored `ResumeCmd`, which names the old settings path.

- **MEDIUM (D2 with the existing machine-file migration):** loading the claude config would write the key D2 retires.
  - `loadAccountConfig` in `accountmigrate.go` runs `migrateRetiredAccounts` on load.
  - That function writes `claude.registered_accounts` into the machine layer through `configengine.Set` (line ~126).
  - It also seeds per-hub usage through `seedMigratedUsage`, which D6 leaves unread.
  - The record does not say this migration is removed or redirected to the machine-wide registry.

- **MEDIUM (D2 and D6 with `SwitchAccount` and `recordBlocked`):** `SwitchAccount` writes the block with `recordBlocked(worktree.AccountDir, …)` into the per-hub store, and it reads `registeredAccounts(claude, …)` from the retired key.
  - D6 moves "the usage-limit block" machine-wide, but the record names only status-line recording as the writer. This writer is not named.
  - If it is missed, a block recorded in one hub is invisible to D9's pick in another hub, which is the scribe-hub fault in a new form.

- **MEDIUM (D9 with the creation pick and the row consumers):** D9 does not say what happens to the worktree-creation pick or to the row's existing readers once the pick moves to each launch.
  - The creation pick is `battencli/accountpick.go` → `keeper.PickAccount(keepRow)`, called from `adoptcli/deps.go` when a worktree is made or taken over.
  - The row readers include:
    - `HeldAccount`, which `boardcli/accountlisting.go:113` uses for D14.
    - `rowConfigDir`, used by the transcript lookup (`transcriptread.go:157`).
    - `launchConfigDir`, used by resume's transcript copy (`resume.go:50`).
  - `launchConfigDir` predicts the next launch's directory from the row. Under a per-session forecast pick, that prediction is no longer the account the resume will run under, so the transcript can be copied into the wrong account's directory.

- **LOW (D1 with the value validators):**
  - `boardengine/task.go` (~305), `boardcli/runsettings.go` (~130) and `dobbyengine/config.go` (~289) accept `default` or a number and refuse a letter.
  - D1's read tolerance and rename both depend on these changing. An older build's validator refusing a letter is already an Open risk, but the current build's three validators are not named as places D1 changes.

**Paths that survive**

- D3's positional map: it never writes the machine file, so no reconcile conflicts.
- `knownConfigDirs` (`transcriptread.go`): it still adds `~/.claude` and the recorded `account.json` directories, so sessions launched earlier on the default login are still found.
- D11: the one `dobbyengine` lookup stays the only reader, and `hubgeom` `BeamModes` reads it the same way.
- D5: `machinecli` `keepLauncher` and `removeGoneLaunchers` are hub launchers only. They never touch a `lym-account-<n>` file, as long as `removeGoneLaunchers` matches only the `lym-hub-` prefix (not verified).
- D10: a hand `lym batten run` pass and a resumed halted run skip admission, and the record bounds that.

**Tool calls**

- Read `accountswitch.go`, the `usagelimit.go` funcs and the `knownConfigDirs` doc. My context held only an agent summary of the switch, the block writer and the config-dir lookup.
- Grepped the `statusLineCommand`/`addStatusLine` callers, the `accountmigrate.go` writes and the `PickAccount`/`HeldAccount`/`DropAccount` callers. My context lacked where run sessions get their status line, whether migration writes the machine layer, and who consumes the row.
