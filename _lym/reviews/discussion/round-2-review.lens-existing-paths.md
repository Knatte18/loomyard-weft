```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced where each decision's state is already written or read by running code.

**Paths traced:**
- D1, beam.yaml rename: `RenameWorktreeValues` → `configengine.Set` in each worktree, committed by `reconcileWorktree`. The letter survives, but **breaks** the claim that it is "added to that list in the same commit".
- D1, entry `account` rename: `carryMovedRunSettings` → `boardengine.RewriteRunSettings`. **Breaks**: that loop skips every entry whose `RunSettings` is empty, so the extension has to drop that skip.
- D1, walk order: `walkHub` runs `reconcileHubWide` and `carryMovedRunSettings` first, then the prime, then every other worktree. Survives for the board and **breaks** for worktree files, which commit after the Bolt step and in another repository.
- D1, `accountEnv.unset` for a directory that resolves to `~/.claude`: survives.
- D2, `migrateRetiredAccounts` and `seedMigratedUsage`: redirected by D2. Survives.
- D2, `checkAccountLayers` and `warnRetiredAccountKeys`: D2 adds the key to the retired set. Survives.
- D3 and D9, `checkHeldRow`, `resolveSetting` and `pickRow`: replaced by the letter, pin and pick rules. Survives.
- D5, `Desktop.Remove` and `Shortnames`: they match only `lym-hub-`, so an account launcher never counts as a hub launcher and the all-hubs launcher is removed correctly. Survives.
- D6, `RecordStatusLine` → `writeUsage`, `SwitchAccount` → `recordBlocked`, `readUsage` in `ShowAccounts`, `AccountOverview` and `pickRow`: D6 names every writer and reader. Survives.
- D7, the status line written at `claudeengine.go:291` and `command.go:510`: D7 says every launch builds the new form. Survives.
- D7, the activity stamp touched by the PostToolUse, PreCompact and PostCompact hooks (`settings.go:57`): survives.
- D9, `SwitchAccount`'s auto-row check against the pin marker: D9 decides from the resolved setting. Survives.
- D9, `rowConfigDir` and `launchConfigDir` for transcript lookups: D9 has them read the run record. Survives.
- D11, `lookupWithPlace` and `entryTaskSetting`: extended by D11. Survives.
- D12, `startOrch`'s StartSpawnWatcher and already-running branches both see a live strand, so both get the check. Survives.
- D13 against a direct `lym config beam --set account=…` in the prime: by D11's design that moves the tasks too, since task_account follows account while unset. Survives.

**Findings:**

1. MEDIUM, design. `_lym/discussion/decision-record.md:41` (D1).
   - D1 says a letter the walk writes that the hub's list lacks "is added to that list in the same commit". For a worktree's beam.yaml that cannot hold:
     - the rename commits inside that worktree, through `RenameWorktreeValues` and `reconcileWorktree`;
     - the list lives in the hub's tracked default claude config in the Bolt checkout;
     - `walkHub` runs the Bolt steps before the worktrees.
   - So the list addition is a separate commit, possibly in an earlier walk. D3 then refuses a letter the list lacks on any machine that receives the worktree's commit before the Bolt one.
   - Evidence: `internal/hubreconcile/walk.go:145-157` (hub-wide and carry before the worktrees), `internal/dobbyengine/reinterpret.go:306-332` (worktree-layer Set), `decision-record.md:72` (D3's refusal).
   - Fix: state that the walk adds every letter its renames will write to the hub's list in the Bolt commit, before it renames any worktree file. Keep "same commit" only for the board entry renames.

2. LOW, design. `_lym/discussion/decision-record.md:40` (D1).
   - "Committed with the step's `run_settings` rename" rests on `boardengine.RewriteRunSettings`, which skips every entry whose `RunSettings` is empty.
   - An entry that sets only `account`, the common case, is never reached.
   - Evidence: `internal/boardengine/runsettings.go:40-44`.
   - Fix: state that the extended step visits every entry that holds an `account` value, whether or not it has `run_settings`.

Tool calls:
- `internal/hubreconcile/walk.go:129-196` (`walkHub`): I read it to learn the order of the hub-wide carry against the worktree renames, which the manifest's span of `walk.go` did not cover.
