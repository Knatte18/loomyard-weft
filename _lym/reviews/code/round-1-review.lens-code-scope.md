```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points and the record's `Added after Discussion` entries.

## Per change: what it traces to

| Change | Traces to |
|---|---|
| `beamsetting.go`: `AccountKey` joins `TaskKeys`; `AccountDefault` comment generalised | Delivers D3 |
| `dobbyengine/config.go`: `AccountKey` alias, CategoryNone classification, `checkTaskSetting` account branch; `config_test.go` rows | D3 |
| `dobbyengine/template.yaml`: `account: "default"` line | D3 (template value `default`) |
| `dobbyengine/template.yaml`: `gate_hold_factor: 1.5  #` becomes `1.5 #` | **none** (see finding 1) |
| `dobbyengine/tasksetting.go`: `LookupAccount`, `lookupWithPlace`, `templatePlace`; `tasksetting_test.go` `TestLookupAccount` | D3 (`LookupAccount` skipping a task's own files); Exports (`LookupAccount`) |
| `configcli_test.go`: default-layer refusal row | D3 (hub default refuses through `DefaultDenied`). `DefaultDenied` is derived from `dobbyengine.TaskSettingKeys()` (`internal/configreg/configreg.go:154`), so no production edit was needed. |
| `dobbyengine/doc.go`, `hubgeom/doc.go` | Forced by D3 and D7 |
| `shuttleengine/worktree.go`: `Names` replaced by `Account`/`WorktreeAccount` | D7 (EngineWorktree hands over value and place); Exports (Worktree's resolved account and its source) |
| `hubgeom/engineworktree.go`: `worktreeAccount`; `liveWorktreeNames` removed; integration test rewritten | D7. The removal is forced: D5 says the prune of absent worktrees "leaves with the old pick". |
| `shuttleengine/accountkeeper.go`: `PickAccount` doc, new `DropAccount`, `SetAccount(value)` | D5 (keeper's `PickAccount` writes rows); Exports (row removal); D10 |
| `shuttleengine/hold.go`, `shuttleengine/doc.go` | D9 engine side (false answer for a fixed row; also an Exports item) |
| `claudeengine/accountstore.go`: `rows` key; `worktrees`/`picked` dropped from the struct but kept on disk; `accountstore_test.go` | D5 (rows key; worktrees left and unread) |
| `claudeengine/accountrow.go` (`settleRow`, `checkHeldRow`, `resolveSetting`, `pickRow`, `checkLogin`, `unregisteredRefusal`, `rowAccount`); `accountrow_test.go` | D5 launch side, D6 whole, added entry "Accounts are registered per hub" (refusal at launch); Exports (row resolution step) |
| `claudeengine/accountenv.go`: `resolveLaunchAccount`, `accountLaunch`, `rowConfigDir`, `known()`; env module read dropped; `accountenv_test.go` | D7 (default unsets, `&lt;n&gt;` exports expanded dir, env.vars no longer reaches a launch, non-numeric record reads as none) |
| `claudeengine/accountkeeper.go`: `PickAccount` through `settleRow`; `DropAccount`; `accountkeeper_test.go` | D5 (PickAccount in place of today's pick); Exports (row removal) |
| `claudeengine/accountpick.go`: `resolveAccount` becomes `findAccount` | Forced by D5/D7 |
| `claudeengine/accountswitch.go` and test | D9 engine side, D7 (non-numeric recorded account) |
| `claudeengine/accountverbs.go`: `SetAccount` and `ShowAccounts`; `accountverbs_test.go` (set, carry-after-set, show) | D10 |
| `claudecli/cli.go`, `doc.go`, `cli_test.go`: `refuseRunSession` and help text | D10 (strand-name refusal, `env -C` route) |
| `claudeengine/resume.go`, `transcriptread.go` and tests | D7 (resume probe and transcript read only read the row); D5 (D4's row clause) |
| `command_test.go`, `settings_test.go`, `worktree_test.go` | Forced by D7 (every launch now unsets or exports) and by the Worktree struct change |
| `claudeengine/doc.go` | Forced by D5, D6, D7, D9 and D10 |
| `docs/reference/claude-accounts.md` | Forced (operator doc of D3, D5, D6, D7, D9 and D10) |

## Per decision: what builds it

- **D3 whole**: built by beamsetting, `dobbyengine` config/template/tasksetting and the configcli test.
- **D7 (but its last sentence)**: built by hubgeom engineworktree, the Worktree struct, accountenv, accountswitch `known()`, resume and transcriptread.
- **D5 account-file and launch side**: built by accountstore, accountrow, accountkeeper, accountenv and transcriptread.
- **D6 whole**: built by `settleRow` (rowAtLaunch for prime and beam), `resolveSetting` and `unregisteredRefusal`. No remnant of a "beams pin" exists in the shuttleengine, hubgeom or battencli packages, so there was nothing left to remove.
- **D9 engine side**: built by accountswitch and the `hold.go` doc.
- **D10 whole**: built by accountverbs and claudecli.
- **Added entry "Accounts are registered per hub" (refusal at launch)**: built by `unregisteredRefusal` and `checkHeldRow`. The `pickRow` registered-only pick was already there.
- **Added entry "A worktree's account is machine-local"**: built by rows living in `AccountDir`, the machine-local scratch tree. A takeover with no row resolves anew at its launch.
- **Exports**: `Worktree.Account`/`WorktreeAccount`, `settleRow`/`PickAccount`, `DropAccount`, `LookupAccount`, and SwitchAccount's false answer. All present.
- **Added entries "Every session shows the account line" and "Old account keys read as absent with a warning"**: not in this part's Delivers line, so no change is owed here. Both are already met before this diff: Prepare adds the status line unconditionally (`claudeengine.go:291`), and `checkAccountLayers` warns of retired keys (`accountconfig.go:127-135`).
- **Out of this part by the Delivers line**: the usage-limit wait (D9's run-loop side), refusal at board write, and the removal of `battencli.PickWorktreeAccount`. The diff correctly leaves all of them alone.

## Findings

1. **NIT · scope**: `internal/dobbyengine/template.yaml`, line `gate_hold_factor`.
   - The commit `dda682107` cuts the two spaces before the comment on the unrelated `gate_hold_factor: 1.5` line to one. Every sibling line keeps two.
   - It traces to no decision and nothing forces it.
   - Evidence: diff piece 005 lines 279–281, and `git diff ... -- internal/dobbyengine/template.yaml`.
   - Fix: restore `gate_hold_factor: 1.5  #`.

Outside my lens: `pattern/PATTERN-config-layers.md` "Per-task beam settings" still lists the keys without `beam.account` and says "The value the task's own worktree sets applies". `beam.account` now departs from that. This is for the affected-set lens.

Tool calls:
1. grep of `DefaultDenied` in configreg and dobbyengine, a grep for "beams pin" remnants, and the template.yaml diff and log. My context had neither how `DefaultDenied` is derived, nor whether any pin code remained, nor which commit made the whitespace edit.
