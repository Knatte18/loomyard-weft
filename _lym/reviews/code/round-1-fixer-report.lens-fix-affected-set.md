```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F1–F8 fix.

Left unchecked: none of the set-based findings (F1, F2, F3, F6, F7, F8). F4 and F5 each concern a single site, so I ran no separate search for them.

**Findings**

1. **MEDIUM.** Changed text: `internal/battencli/accountpick.go` `firstSessionKindAndModel` (the `modelspec.LoadRegistry(dirs)` read), its doc comment ("lays the entry's run profile and run settings over the settings prime reads"), and `docs/reference/claude-accounts.md` ("It reads the settings with the task's run profile and run settings laid over the hub's").
   - **Summary:** The F2 overlay covers the setting lookup but not the model registry, so a task's or profile's `models` run settings are still ignored.
   - **Evidence:** `models` is a registered module (`internal/configreg/configreg.go:178`). `modelspec.ConfigSpec` (`internal/modelspec/load.go`) says "The template's aliases meet no category, so the local layer may hold them and any alias of its own", so run settings may set an alias and Seed-Child lays it into the task's local layer. `registry, err := modelspec.LoadRegistry(dirs)` reads only `fabricengine.ConfigDirs(prime)` and never sees `documents["models"]`.
   - **Effect:** With `run_settings.models.opus` remapped to another model or engine, the reservation names the hub's model, and `KeepsAccounts` judges the hub's engine. An alias defined only in run settings fails to resolve, so the start reserves with no kind or model.

The other sets are covered:
- **F1:** every reader error returns through the one warn path, and I found no sibling claim about the reservation left stale.
- **F3:** the one caller of `FirstSessionOf` and every `engineAheadCheck` reference are updated.
- **F6:** the one resolve site checks the engine.
- **F7:** a typed `--child-driver` reaches the reader through the prime seed.
- **F8:** my search of non-test Go for inline model-key literals found none left outside `keys.go`.

**Tool calls**
1. Grep for `FirstSessionOf` and the Ahead-Check engine references: my context lacked a repo-wide caller list after the rename.
2. Grep for reservation claims in `internal` and `docs`: my context held only the edited doc span and `accountpick.go`.
3. Grep for inline and unexported model-key uses: my context held no repo-wide search for F8's sibling seats.
4. Grep for child-driver sources, `LoadRegistry` and the jacquard rows: my context lacked the registry loader and the other sources of the driver.
5. Grep and read of `configreg` and `modelspec.ConfigSpec`: my context lacked whether run settings may set `models`.

I created no throwaway repositories.
