```yaml
lens: fix-consistency
outcome: reported
```

No findings.

- **F1 (`Actions` moved to `export_test.go`):** no other reference to `stopclass.Actions` remains. The only caller is `stopclass_test.go:191` and `:204`, and the `RenderActions` doc comment no longer names it.
- **F2 (first-triage clearing):** the `TriageState.Since` doc ("a record without it holds every covered note at the first triage") and the `advanceTriage` doc ("at the first triage, every one") both agree with the new `Seen` and `DueListed` clearing. No other site in `internal/dobbyengine` restates the old behaviour.
- **F3 (board check):** `assertConfigDirClean` is still used elsewhere (`ensure_integration_test.go:981`, `:1016`, `:1391` and `ensure_crossmodule_integration_test.go:191`), so it is not orphaned. The `assertBoardCleanBut` doc comment matches what it runs.
- **F4 (rename in `bar.go`):** no `autonomyOnCondition` remains anywhere in the repository outside `_lym` and `.lym`.

Calls made:
1. `grep` for `stopclass.Actions`, `Actions()`, `autonomyOnCondition` and `assertConfigDirClean` across `.go` and `.md` files, excluding `_lym` and `.lym`. This checks for stale twins across the repository, which my context did not show.
2. `grep` in `internal/dobbyengine` for first-triage and older-build wording. This checks for a sibling doc that restates the old record handling.

I created no throwaway repositories.
