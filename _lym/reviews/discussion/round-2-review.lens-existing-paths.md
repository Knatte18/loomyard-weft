```yaml
lens: existing-paths
outcome: reported
```

Task: existing-paths lens. I traced every existing code path that writes, reapplies or reads state the record changes.

**Paths traced, per decision:**
- D4 / added entry "Old account keys read as absent with a warning": `configengine.readLayers` → `ValidateMachine` runs on the machine file for every claude load (`LoadOrTemplate`, `Layers`). That covers `claudeengine.LoadConfig`, `loadConfigOrRefuse` at the launch, switch, pick, set, show and statusline sites, codex's `UserSetupSource` (`usersetup.go:74`) and `shuttleengines` `CheckLoad`. **Breaks:** the old keys are refused in configengine before claudeengine can read them as absent.
- D4 `--unset` way forward: `configengine.Unset` → `RemoveKeys` with no load. Survives.
- D5 row drop: `pairteardown` → `remover.Remove` survives. `lym fabric prune --apply` (`fabriccli/fabric.go:863` → `fabricengine/prune.go`) removes pairs without pairteardown. **Breaks:** the row is left behind.
- D5 creation: `battencli/wire.go:1231` (new pair, after `top.Add`) and `wire.go:1171` (complete pair re-entered, keep-entry) both reach the replaced pick. Adopt reaches it through `adoptcli/foreground.go:128,331`. Survives, provided both batten sites run D5's stop.
- D5 old map: `accountpick.resolveAccount` and `SwitchAccount` read `Worktrees`. The record retires them. Survives.
- D7 status line: `claudeengine.go:281` and `command.go:505-511` add the line only when `launched.Account` is set. The record changes this. Survives. A running session's settings still carry `lym claude statusline '&lt;old name&gt;'`. **Breaks** (display only) until the session relaunches.
- D7 `env.vars` `CLAUDE_CONFIG_DIR`: `accountenv.resolveLaunchAccount` falls back to it. D7 retires that fallback. Survives.
- D9 wait: `accountrelaunch.switchAccountAtLimit` and `switchAtLoadLimit` are covered for a false switch. A switch that errors takes the same not-handled return, and D9 does not say whether it waits. **Partly breaks** (see F-c).
- D2: `hubgeom.TaskSettingChain` is the only chain builder, and `LookupPlanAhead` merges into it. `BeamModes` reads worktree files only and is unaffected. Survives.
- D3: `beamsetting.TaskKeys` feeds `DefaultDenied` and hubreconcile's per-task move. D1 refuses `beam.account` in `run_settings` and profiles, so the Seed-Child copy never carries it. Survives.
- D10: `SetAccount` writes `Worktrees`. The record replaces it with a row write. Survives.

**Findings:**

**F-a — BLOCKING, design, `_lym/discussion/decision-record.md:109`**
- **Summary:** The added entry asks the claude engine to read the old keys as absent, but configengine refuses them first. D4 still says "is refused by the claude engine's own load check" and does not name the configengine change the entry needs.
- **Detail:**
  - Every claude load goes through `configengine.readLayers`, which runs `ValidateMachine` on the machine file before claudeengine sees it.
  - With `accounts` turned into a map, an old list gets "the template holds a different shape".
  - `account_pins`, dropped from the template, gets "is not in the template". Only `RetiredKeys` with `CategoryMachine` would admit it.
  - `accounts` keeps its name, so no retired key can cover the old list.
  - Codex launches reach the same load through claude's `UserSetupSource`, so they are refused too.
- **Evidence:**
  - `internal/configengine/layers.go:511-516` and `layers.go:357-370`
  - `internal/shuttleengine/claudeengine/config.go:82`, where `RetiredKeys` holds only `deny_agent_tool`
  - `internal/shuttleengine/codexengine/codexengine.go` → `shuttleengines.go:78`, and `claudeengine/usersetup.go:74`
- **Fix:** Fold the added entry into D4. State how an old-shape `accounts` and `account_pins` pass the machine-layer check: for example, a `RetiredKeys` entry for `account_pins` and a shape exemption for a list under `accounts`. Then claudeengine reads them as absent and warns. Change the D4 criterion, the Constraints bullet and Open risks to match.

**F-b — LOW, design, `_lym/discussion/decision-record.md:128`**
- **Summary:** D5 says the pair's teardown is the path that removes a task worktree, but `lym fabric prune --apply` also removes stale and orphaned pairs, outside pairteardown. Their rows outlive them.
- **Detail:**
  - The prune in `PickAccount` that clears such rows today leaves with the pick.
  - A later re-entry of Worktree-Create through the "complete" keep-entry branch would keep a stale row.
- **Evidence:** `internal/fabriccli/fabric.go:863`, `internal/fabricengine/prune.go:1-25`, `internal/battencli/wire.go:1171`, `internal/shuttleengine/claudeengine/accountkeeper.go:44`
- **Fix:** Name the removal paths that drop a row, prune included. Alternatively, drop rows whose worktree the hub no longer holds at each row write.

**F-c — LOW, design, `_lym/discussion/decision-record.md:196`**
- **Summary:** D9 waits on a false switch, but a switch that errors returns the same not-handled result. D9 does not say whether a fixed-account run then waits or falls through to `retryAPIError` and ends as `OutcomeAPIError`.
- **Detail:** Examples of an error here are an account-file read or lock failure.
- **Evidence:** `internal/shuttleengine/accountrelaunch.go:138-141` and `accountrelaunch.go:51-53`
- **Fix:** State that a failed switch on a fixed or missing row waits like a false one.

**F-d — LOW, design, `_lym/discussion/decision-record.md:170`**
- **Summary:** A session launched before the landing keeps `lym claude statusline '&lt;old name&gt;'` in its settings. The updated binary refuses names other than `default` and numbers, so the status line errors until the session relaunches. D7 does not mention this.
- **Evidence:** `internal/shuttleengine/claudeengine/settings.go:266-267`, `claudeengine.go:281`, `accountverbs.go:172-177`
- **Fix:** State that `lym claude statusline` with an old name prints the line without recording a reading. Alternatively, state that such a session shows an error until its next launch.

Tool calls:
1. Grep of claude config loaders and the spec's `RetiredKeys`: the manifest did not hold who loads the claude module.
2. `claudeengine/config.go` `ConfigSpec` and `LoadConfig`, plus `shuttleengines` `CheckLoad`: needed to see the spec's key tables and the strict-load path.
3. Grep of account-file writers, teardown and `accountkeeper.go`: the manifest lacked the pick's prune and the teardown path.
4. `battencli/accountpick.go` and the callers of `AccountKeeper` and the worktree-removal verbs: needed the creation and removal sites.
5. `battencli/wire.go` pick sites, rebuild grep and `fabricengine/prune.go` header: needed the order of creation versus pick and the prune's scope.
6. Callers of fabric's removal verbs: needed to check whether any path removes a pair outside pairteardown.
