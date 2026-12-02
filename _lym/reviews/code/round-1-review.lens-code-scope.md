```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each hunk of the diff to the goal points and added entries of the board entry under `## Goal`, then report the scope findings.

**Goal points and added entries, with the changes that build each**

- **G1: the registry record in its own directory under the per-user state directory, named by lymdirs.** Built by C1 and C2.
- **G2: the one-time seed from `~/.claude-account<n>`.** Built by C2 (`seedNumbers`, `registeredNumbers`, `updateRegistry`).
- **G3: register `<n>` creates a missing directory and links only the absent shared entries; unregister.** Partly built by C2, C11 and C12. The linking is built only for a directory register creates. See finding F1.
- **G4: `claude.registered_accounts` and its thresholds join the retired account keys.** Built by C3, with C4 and C5 forced by it.
- **G5: the retired accounts migration writes the registry.** Built by C6.
- **G6: a default row or record reads as none.** Built by C7.
- **G7: the threshold check of the auto pick goes.** Built by C8.
- **G8: login and run `<n>`, the chooser and its refusal on a non-terminal standard input, the child logged and waited on.** Built by C2 (`OperatorLaunch`), C12 and C13. The letter form is left to account-letters, as the goal says.
- **G9: `lym-account-<n>` launchers, added by register and removed by unregister, kept equal to the registry by machine start; the gone-hub removal matches only hub launchers.** Built by C12, C14 and C15.
- **G10 (Exports): the registry methods and the operator launch on `shuttleengine.AccountKeeper`.** Built by C11 and C2.
- **A1, "Lettered accounts wait for config-version-skew":** nothing to build, and the diff writes no letter to a board entry or `beam.yaml`. Consistent.
- **A2, "F15":** edits only the record's Open risks list, so nothing in the diff is due.

**Changes, each with what it traces to**

- **C1** — `lymdirs` `ClaudeRegistryDirName` and `ClaudeRegistryFileName`, with the `doc.go` line: G1.
- **C2** — new `claudeengine/accountregistry.go` (registry, seed, register, unregister, `RegisteredAccounts`, `OperatorLaunch`) and the `registryDir` field: G1, G2, G3, G8, G10.
- **C3** — `accountconfig.go` retires the key, `config.go` drops the field, open map and category and adds the retired key, and `template.yaml` drops the key: G4.
- **C4** — `configengine.HasMachineLayer`, its use in `LayerFile`, and `configcli/hubwide.go`: forced by G4. Without it, claude has no machine key left, so its machine layer, and with it the retired-key warning and migration, would no longer load.
- **C5** — `configreg_test` expectations: forced by G4.
- **C6** — `accountmigrate.go` writes the registry, seeds no usage, and drops the gate on the account directory and on "registers no account": G5.
- **C7** — `accountrow.usable` and `checkHeldRow` drop the default case, and `RecordStatusLine` stops writing a default record: G6.
- **C8** — `accountpick.go` drops thresholds, and `accountverbs` `ShowAccounts` and `AccountOverview` drop the threshold text: G7.
- **C9** — `settleRow`, `resolveLaunchAccount`, `launchConfigDir`, `SwitchAccount`, `CheckAccountNumber`, `PickAccount` and `addAccountConfigDirs` read the registry instead of the config: forced by G1 and G4.
- **C10** — refusal and warning texts now name `lym claude account register` and `lym claude login`: forced by G4 and G8.
- **C11** — new methods and types on `shuttleengine/accountkeeper.go`: G10.
- **C12** — `claudecli/machine.go` (register and unregister with launchers, login, run, chooser, the operator's session): G3, G8, G9.
- **C13** — `claudecli/cli.go` `machineKeeper` and `runWith`, the help text, and `doc.go`: forced by C12.
- **C14** — `desktoplauncher` `AddAccount`, `RemoveAccount`, `AccountNumbers`, `launcherNames`, the `content` and `write` refactor, and `doc.go`: G9.
- **C15** — `machinecli` `accountNumbers` dependency, `registeredAccountNumbers`, `keepAccountLaunchers`, the result fields, and the help text and `doc.go`: G9.
- **C16** — `docs/overview.md` and `docs/reference/claude-accounts.md`: forced docs for G1–G9.
- **C17** — the comment on `account` in `dobbyengine/template.yaml` named the retired key: forced by G4.
- **C18** — tests in `battencli`, `boardcli`, `hubgeom` (dropping `t.Parallel` because they set `HOME`), `shuttleengines` and `tokencount`, plus the engine tests: forced by G1 and G4. The tests the record asks for (tier0 D2, tier1 D4, tier0 D5) also trace to G2, G3, G8 and G9.

No change is unrequested scope.

**Findings**

**F1 — MEDIUM, scope.** Location: `internal/shuttleengine/claudeengine/accountregistry.go`, `RegisterAccount`.
- **Summary:** register links the shared entries only into a directory it has just created. An existing `~/.claude-account<n>` gets none of its absent `settings.json`, `plugins` or `CLAUDE.md` links. The goal asks for "linking only absent shared entries", and D2 says "each only when absent, never replacing an entry". That clause only means something if register also links into an existing directory, skipping each entry already there. Tier0 criterion: "links only the absent shared entries".
- **Evidence:**
  - diff 016, lines 552–559: `if _, err := os.Lstat(dir); errors.Is(err, fs.ErrNotExist) { makeAccountDir… }`, with an existing directory left alone.
  - diff 016, lines 94–104: test row `RegisterAddsTheNumberAndLeavesAnExistingDirectoryUntouched` pins the opposite reading.
  - `_lym/landing/summary.md`, line 54, states this as a design decision.
  - Board entry body: "creating a missing directory and linking only absent shared entries".
- **Fix:** link each shared entry `~/.claude` holds into the account directory whenever that entry is absent there, existing directory or not, never replacing one. Update the test row and `docs/reference/claude-accounts.md` to match.

Tool calls: none. I created no throwaway repositories.
