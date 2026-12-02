```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change, I checked what calls, reads, asserts or describes the changed item, to see what the diff left wrong.

**Per change: the set found, covered or not**

- **`shuttleengine.Worktree.Account` now takes `pin`.** Set: `hubgeom/engineworktree.go`, `claudeengine/accountrow.go` `accountSetting`, `accountverbs.go` `ShowAccounts`, and the claudeengine and hubgeom tests. All are covered.
- **`HeldAccount.Pinned`, the `pinned` key on the account row, the new `rowPin` mode and `decideRow`.** Set: `accountkeeper.go`, `accountenv.go` (launch and `launchConfigDir`), `battencli/accountpick.go` (`PickAccount` by way of `rowFresh`/`rowKeep`), `hubgeom/listedaccount.go`, and the claudeengine tests that now mark rows as pinned. All are covered.
- **`SetAccount` meaning (letter pins, auto clears).** Set: claudecli `Long`, claudeengine `doc.go`, `docs/reference/claude-accounts.md`, the PATTERN background, and `boardcli/runsettings.go`'s account-change notice. The notice is not covered (F1).
- **`ShowAccounts` output.** It now marks `(pinned)`, but the label still reads `beam.account`. Partly covered (F5).
- **`LookupAccount` split into task and orch walks, `LookupTaskAccount`, `LookupOrchAccount` and `LookupWithSource` for both account keys.** Set: `engineworktree.go`, `hubgeom/beammodes.go` `readBeamSetting`, `listedaccount.go`, dobbyengine `doc.go`, the `TaskSettingPlace.Absent` doc, and the PATTERN background. The `Absent` doc and the background's absent-beam bullet are not covered (F3).
- **`beam.task_account` key (`TaskKeys`, `ConfigSpec`, template, `checkTaskSetting`, `DefaultDenied` through `TaskSettingKeys`).** Set: `configreg` `DefaultDenied`, the `hubreconcile` move by way of `TaskSettingKeys`, `LoadConfig`, `CheckLocalValues`, `hubgeom` `BoardSettingKeys`, `boardengine` `checkProjectRunSettings` and `normalizeTask`, `runprofile` `RefuseAccountSetting`, and the docs of `configreg` `PrepareRunSettings` and `runprofile/doc.go`. Those last two docs are not covered (F4).
- **`hubgeom.BeamModes` now reads `TaskAccount` and the per-entry `Accounts`, plus the new exported `hubgeom.ListedAccounts`.** Set: the boardengine render, view and settings table, the hubgeom tests, and `hubgeom/doc.go`. The package doc is not covered (F2).
- **Board account cell (`ListedAccount.Cell`/`Text`, `RowAccount` changed to `RowLetter`, `buildView` takes `modes`, `ViewEntry.Account`, `board.html`).** Set: the callers in `board.go`, `expect.go` and `render.go`, `boardcli/accountlisting.go`, the boardcli and boardengine docs, the tests, and the `docs/reference` "What the views show" section. All are covered.
- **Declared PATTERN change to `PATTERN-config-layers`.** `PATTERN.md` line 16 and line 3 of the background already carried the declared text at the base, and the background body lists `beam.task_account`. It lands.
- **Commit messages.** There are no `Pattern-Departure`, `Loosened-Check` or `Root-Cause` trailers, and none are needed. Covered.

**Findings**

- **F1 — MEDIUM, consistency.** `internal/boardcli/runsettings.go:117`: the account-change notice is now wrong.
  - It says the change "leaves the running worktree on the account it has; `lym claude account set` in the pair moves it".
  - Since this diff, every launch resolves the account from the chain, so an unpinned task's next session already takes the new entry account (`accountrow.go:126-140`).
  - `account set <letter>` now pins the worktree, which would then override every later entry change.
  - A pinned worktree ignores the entry change, and the way to follow it is `set auto`.
  - Evidence: `internal/boardcli/runsettings.go:116-118`, `internal/shuttleengine/claudeengine/accountrow.go:126-140`.
- **F2 — LOW, consistency.** `internal/hubgeom/doc.go:75` and `:102`: the package doc is stale.
  - It says `BeamModes` reads "beam.autonomy, beam.pull_request, beam.window_placement and beam.account". It omits `beam.task_account` and the per-entry accounts, and it never names the new exported `ListedAccounts`.
  - It says `EngineWorktree`'s closure "reads `beam.account`", while it now resolves a task's pin and `task_account`, and an orch's own account.
  - Evidence: `internal/hubgeom/doc.go:75,102-104`, `internal/hubgeom/beammodes.go:81,193`, `internal/hubgeom/listedaccount.go:33`.
- **F3 — LOW, consistency.** Absent-beam docs name only `beam.account`.
  - The `TaskSettingPlace.Absent` doc still says the lookup "passes it over for every key but beam.account", but a `beam.task_account` lookup now stops at an absent beam too (`lookupAccountWithPlace` serves both keys).
  - The PATTERN background bullet "`beam.account` is the exception to the pass", with its way forward of setting `account` on the task's entry, is unchanged and does not mention `task_account` or the orch walk.
  - Evidence: `internal/dobbyengine/tasksetting.go:48-50,200-204,273-274`, `pattern/PATTERN-config-layers.md:139-142`.
- **F4 — LOW, consistency.** Run-settings refusal docs cover only `beam.account`.
  - `configreg.PrepareRunSettings`' doc says "The beam account is refused naming the entry's account field".
  - `runprofile/doc.go` says "A block never sets `beam.account`".
  - Neither mentions that `beam.task_account` is now refused too, with a way forward that names the prime's or a beam's `beam.yaml`.
  - Evidence: `internal/configreg/runsettings.go:43,66`, `internal/runprofile/doc.go:9-10`, `internal/runprofile/runprofile.go:19-23`.
- **F5 — LOW, consistency.** `ShowAccounts` mislabels where the account came from.
  - It prints `beam.account <value>, set in <place>` (label `accountSettingKeyName`) even when the value came from the pin or from a place's `beam.task_account`. The updated test shows this: "beam.account 1, set in the pin".
  - The claudecli group `Long` still says show prints "the beam.account it follows".
  - Evidence: `internal/shuttleengine/claudeengine/accountverbs.go:189-193`, `internal/shuttleengine/claudeengine/accountverbs_test.go` (diff line 327), `internal/claudecli/cli.go:42-43`.

**Tool calls**

1. A grep for stale phrases about the old row and listing behaviour across the code and docs, since my context held only the diff's files.
2. A grep for every file naming `beam.account`, `account set` or `task_account`, to find describers outside the diff.
3. A grep of the account mentions in the untouched files that call 2 found.
4. Reads of `boardcli/runsettings.go:95-125`, `hubgeom/doc.go:70-105`, `configreg/runsettings.go:38-46` and `runprofile/doc.go:5-12`, to check the context of the stale-looking lines.

I created no throwaway repositories.
