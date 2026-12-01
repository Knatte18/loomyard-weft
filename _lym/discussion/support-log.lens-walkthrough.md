```yaml
lens: walkthrough
outcome: reported
```

Lens: walkthrough. I ran each decision's mechanism on one concrete case, step by step.

**Findings**

1. **MEDIUM** — D5 (the launch-time fill), D6 and D10 (`show`): the claude engine is never handed the value it has to resolve.
   - D5's fill for a worktree with no row, D6's resolution at each orch or beam launch, and D10's "where its value came from" all happen inside `claudeengine`.
   - At launch `claudeengine` knows only what `hubgeom.EngineWorktree` gives it: `shuttleengine.Worktree{Name, Kind, AccountDir, Names}`. It has no board, no chain and no lookup.
   - The record never says how the resolved `beam.account` and its source reach the engine. For example, `EngineWorktree` could gain a resolver closure built from `hubgeom.TaskSettingChain` and `dobbyengine.LookupAccount`.
   - Without that channel, the step that needs the project chain's value gets nothing.
   - Evidence: `internal/shuttleengine/worktree.go`, the `Worktree` struct; `internal/hubgeom/engineworktree.go`, `EngineWorktree`. Under `PATTERN-shuttle-provider-seam`, `claudeengine` cannot read the board itself.

2. **MEDIUM** — D5: the new row shape conflicts with the old file, and the old file fails to decode rather than being treated as "no row".
   - Today `accountFile.Worktrees` is `map[string]string` (`accountstore.go`).
   - D5's row records two things, the value and the account. If that becomes a struct under the same `worktrees` key, an existing file fails to decode before any per-row check runs.
   - So "a row that names an account in the old naming resolves again" cannot happen. The read errors out, and every launch that reads the file is refused.
   - The record should state the row's encoding: a new key, or a string encoding that an old row cannot be mistaken for.
   - Case: neve's file holds `{"worktrees":{"x":"account2"}}`, and the next launch reads it with the new type.

3. **MEDIUM** — D11: the README column is not machine-independent, which contradicts D11's own rationale.
   - The column shows the value D2 resolves for every entry, and D2 reads a task's worktree files and passes over a beam whose worktree is absent.
   - Case: tasks under beam B, which sets `account: 2` in its `beam.yaml`.
     - On B's owner machine they render `2 (inherited)`.
     - On another machine B is passed over, so they render P0's value.
     - A task's untracked local `beam.yaml` also changes its row on the one machine that holds it.
   - The committed README then changes depending on which machine renders it.
   - Today `BeamModes` limits this to the root and beam rows, which show no value when absent. Task rows have no such rule.

4. **LOW** — D3: "A task's worktree files may set it too ... and then win for that task's next resolution."
   - A task resolves once, at Worktree-Create (D5). That is before Seed-Child writes its local layer.
   - Seed-Child rewrites the local layer to equal `run_settings`, and `run_settings` refuses `beam.account` (D1).
   - So a worktree-file `account` has no next resolution to win. It only affects display and `show`.
   - Either drop the sentence, or say it acts only through D10's `set`, or after a missing-row fill.

5. **LOW** — D1: the notice timing leaves the Worktree-Create row uncovered.
   - `prepareRunSettings` gives no notice while the run is at Worktree-Create or Seed-Child.
   - The account is resolved during Worktree-Create. A change written while that row runs may or may not be picked up, and no notice is given.
   - The notice should cover a run at or past Worktree-Create.

6. **LOW** — D7 and D13: `RecordStatusLine` refuses a name `claude.accounts` does not list.
   - D4 lets a fixed number go unlisted, and `default` is never listed.
   - D7 says the status line runs on every account, but the record never says the listing check goes away.
   - Case: `account: 3` with 3 unlisted. The status line errors, and D13's `account3: [...]` line never shows.

7. **LOW** — D5: an old account name that is a bare number is read as that numbered account.
   - The old name regex `^[a-z0-9-]+$` allows a name such as `1`.
   - An old row naming `1` then reads as fixed account 1, at `~/.claude-account1`, not as "old naming".
   - This is rare, and it applies only if finding 2 is fixed by keeping string rows.

**Per decision: case used and whether the purpose is met**

- D1: `upsert account: 2` (a JSON number) on a task; on a beam project; in `run_settings` `beam.account`. Met; the gap is finding 5.
- D2: task T, under plain project P3 with `account: 1`, under P0; T's worktree is present and sets nothing, so the value resolves to 1. Met.
- D2: `plan_ahead` on an entry with no worktree. The entry place comes first. Met.
- D3: P0 is set through the prime's `beam.yaml` `account: 1`, and the default `beam.yaml` is refused. Met; the worktree-file sentence is finding 4.
- D4: neve's machine file still holds the old list. It is refused, and the refusal names `--unset`; the machine-layer unset exists in `configcli`. Met. The launch outage is listed in Open risks.
- D5: a task under P0=1 at Worktree-Create. The row is written, and a missing directory stops the run. Met at creation; the launch-time fill is broken (findings 1 and 2).
- D6: the prime orch with P0=auto hits a limit. `SwitchAccount` writes account 2, Resume relaunches, and the `auto` row keeps 2. P0 then changes from 1 to auto: the fixed row is replaced by a pick. The mechanism is sound, but its input is missing (finding 1).
- D7: a `default` launch with `env.vars` setting `CLAUDE_CONFIG_DIR` unsets the variable; a launch on `2` exports the expanded directory. Met; the status-line listing gap is finding 6.
- D8: accounts 1 (no five-hour window, seven-day at 40%) and 2 (no reading). 2 is picked. Met.
- D9: an `auto` row on 2 hits a limit. The block is recorded, the pick excluding 2 takes 1, and the result is true. A fixed row gives false and the run waits on the existing path. Met.
- D10: `set auto` in a task worktree writes the row; `set` in the prime is refused. Met for `set`; `show`'s source line is finding 1.
- D11: tasks under a beam, rendered on two machines. Not met (finding 3).
- D12: review checks only. Nothing to run.
- D13: the reading `{five_hour: 1, seven_day: 0}` for account 2 renders as `account2: [5h: 1%] [7d: 0%]`. Met, provided finding 6 is fixed.

**Tool calls**

1. `grep` of `shuttleengine.Worktree` and its `AccountDir:` builders, to learn what the claude engine knows at launch. My context had only the subagent's summary, not the struct.
2. `sed` of `hubgeom/engineworktree.go` and `Claude.SetAccount`, to see how the engine's worktree is built and what `set` writes today. My context had neither body.
3. `grep` of `configcli`'s machine-layer handling and `accountFile.Worktrees`, to check D4's `--unset` path and the current row encoding. My context lacked both.
