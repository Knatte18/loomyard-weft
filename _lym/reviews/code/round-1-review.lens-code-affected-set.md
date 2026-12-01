```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change, I list what reads or describes it and whether the diff keeps that consistent.

**Per change, the affected set and whether it is covered**

1. **`beamsetting.TaskKeys` gains `AccountKey`** (`internal/beamsetting/beamsetting.go`).
   - Covered: `configreg`'s `DefaultDenied` derives from `dobbyengine.TaskSettingKeys()` (`internal/configreg/configreg.go:154`), and the diff adds a configcli test row for it.
   - Covered: `dobbyengine/config.go:228,254` (the LoadConfig and CheckLocalValues loops), with test rows added.
   - Covered: `dobbyengine/hubdefaults.go:76`, the move of a value the hub default holds into the prime. It applies to `account` with no change needed.
   - Not affected: `ReinterpretPerTaskSettings` (`internal/dobbyengine/reinterpret.go:281`) works from retired replacements, not from `TaskKeys`.
   - Covered: `dobbyengine/doc.go`, `template.yaml` and the beamsetting package doc.
   - **Not covered:** `pattern/PATTERN-config-layers.md`, "## Per-task beam settings" (finding F1).
2. **`checkTaskSetting` accepts `account`.** Covered: `config_test.go` rows and the `LoadConfig` doc comment.
3. **`LookupAccount` and `lookupWithPlace`.** The one caller is `hubgeom/engineworktree.go:55`, which is covered. `LookupWithSource` keeps its signature, so its callers are unchanged.
4. **`Worktree.Names` removed and `Worktree.Account` added** (`internal/shuttleengine/worktree.go`). The earlier grep found no remaining production reader of `.Names()` on a Worktree. Covered: `EngineWorktree` and its integration test, `worktree_test.go`, the hubgeom doc and the shuttleengine doc.
5. **`AccountKeeper` gains `DropAccount` and `SetAccount` changes its parameter name** (`internal/shuttleengine/accountkeeper.go`).
   - Only `claudeengine` implements the interface (grep), so there is no fake to update.
   - No production caller calls `DropAccount` yet; the Exports line defers that to account-at-worktree-create.
   - Covered: `PickAccount` callers `battencli/accountpick.go:27`, `battencli/wire.go:1171,1231` and `adoptcli/deps.go:87`. `PickWorktreeAccount` still logs a refusal at Warn, which the Delivers line allows ("until account-at-worktree-create replaces that call").
6. **The `SwitchAccount` contract changes.** Callers are `accountrelaunch.go` (`switchAtLoadLimit`, `switchAccountAtLimit`) and `session.go`'s `SwitchAccountOnLimit`. They only read the bool, which still means the same. **The interface doc in `hold.go` is not covered** (finding F2).
7. **The account file `rows` key and the `worktrees`/`picked` fields dropped from the struct.** Covered: `accountstore_test.go`, `resume_test.go`, `transcriptread_test.go`, `command_test.go` and `accountenv_test.go` seeds all move to `seedRows`. The old keys survive through `internal/state`, and a test pins that.
8. **The launch now always sets or unsets `CLAUDE_CONFIG_DIR`.** Covered: `settings_test.go` lead, `command_test.go` `openLines`, the claudeengine doc and `docs/reference/claude-accounts.md:96`. `transcriptread.go` still searches the env module's directory, which the change description states is deliberate.
9. **`lym claude account set` and `show` text and behaviour.**
   - Covered: `claudecli` `Long`, `doc.go`, `cli_test.go` and `docs/reference/claude-accounts.md`.
   - `boardcli/runsettings.go:115` reads "`lym claude account set` in the pair moves it". That stays true, since an operator in the pair is not refused.
   - `docs/research/cleanup/unused-features-2026-11-18/report.md:47` is a dated measurement report and needs no edit.
10. **Commit messages and departures.** No commit in the range carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. The directive declares no PATTERN changes, so nothing is owed under "Declared PATTERN changes landed".

**Findings**

- **F1 — MEDIUM — consistency — `pattern/PATTERN-config-layers.md`, "## Per-task beam settings".**
  - The rule lists the per-task keys as `beam.pull_request`, `beam.land_notice`, `beam.autonomy`, `beam.run_watch`, `beam.window_placement` or `beam.plan_ahead`. It does not include `beam.account`, which the diff adds to `TaskKeys`.
  - Its bullets also say "The value the task's own worktree sets applies. A task sets it through its board `run_settings`". `LookupAccount` does the opposite for `beam.account`: it skips the task's own files.
  - The diff updates `dobbyengine/doc.go` and the `tasksetting.go` header to state the exception, but leaves the repository's rule document describing the old key set.
  - Evidence: `pattern/PATTERN-config-layers.md` (Rule line and the first bullet under "## Per-task beam settings"); `internal/dobbyengine/tasksetting.go:135` (diff 005, lines 119–132).

- **F2 — LOW — consistency — `internal/shuttleengine/hold.go:108`.**
  - The `AccountSwitcher.SwitchAccount` contract still says "A session that launched on a directory no account lists records nothing and reports false."
  - After the diff, a session on `default` records a block. A session whose recorded account is of no known form records nothing, but on an `auto` row it switches and reports true, which the test row `ARecordedAccountOfNoKnownFormBlocksNothingAndAnAutoRowSwitchesFromItsOwnAccount` pins with `wantRelaunch: true`.
  - The diff edited the lines just above this one (diff 007, lines 59–62) and left this sentence wrong.
  - Evidence: diff 007 lines 55–63; diff 009 lines 214–224; `claudeengine/accountswitch.go` (diff 008, lines 655–672).

- **F3 — NIT — consistency — `docs/reference/claude-accounts.md:24`.**
  - The doc says "A task worktree resolves its row once, at its first launch, and keeps it."
  - The creation pick also resolves and writes the row: `PickAccount` → `settleRow(rowFresh)`, reached from `battencli/wire.go:1231` through `PickWorktreeAccount`.
  - So a task worktree made by batten or adopt gets its row at creation, and a launch-time fill happens only for a worktree with no row.
  - Evidence: diff 001 line 24; diff 008 lines 363–416; `internal/battencli/wire.go:1231`.

Tool calls:
1. Grepped docs, contracts, plugins and the Go code for the account verbs, `account_pins`, `"worktrees"`, `PickWorktreeAccount` and `CLAUDE_CONFIG_DIR`, to find readers outside the manifest.
2. Grepped the `TaskKeys` consumers, battencli's creation-pick call sites, the `AccountKeeper` implementers and `PATTERN.md`, to settle the affected set of the key and interface changes.
3. Read the rest of `docs/reference/claude-accounts.md` and `ReinterpretPerTaskSettings`, because the diff showed only hunks of the doc and the reinterpretation was not in the manifest.
