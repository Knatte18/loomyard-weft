```yaml
lens: fix-consistency
outcome: reported
```

Task: the fix-consistency lens, looking for twins and cross-references the change set left stale.

**Findings**

1. LOW. Changed text: `land` now refuses a strand that is neither empty nor an orch (`internal/beamcli/land.go`, `landAdmitsStrand`).
   - The reed menu entries `label: land` / `run: lym beam land {slug}` in `internal/reedengine/template_posix.yaml:56-58` and `template_windows.yaml:56-58` run the same verb.
   - Neither template nor its comments say which session a menu item runs in.
   - If reed starts the item in a session whose `LYM_STRAND_NAME` names a non-orch strand, the menu's "Land {slug}?" action is now refused.
   - I did not verify what strand a menu item runs under, so this may be a non-issue.

No other stale twins found:
- `role-beams.md:70` and `role-autonomy.md:161` still hold: "only on the operator's word" is consistent with the new orch-or-shell admission.
- `internal/beamcli/doc.go:71` and `internal/dobbyengine/doc.go:197` agree with the new notice text.
- The `<review|off|trail>` literal exists nowhere else in non-test code. The `merge-in` list in `boardengine/store_test.go:94` is a different, entry-level key.
- `CarryBeamTaskSettings` already drops `merge-in`, so the new `RenameRunSettingsValues` drop matches its twin.

**Calls made**
1. `grep -rn "beam land"` over `.md`, `.go` and `.yaml`: looked for sibling mentions of the verb whose admission changed.
2. `grep -rn "merge-in"` in `boardengine`, `docs` and `contracts`: looked for other lists of `pull_request` values.
3. `sed` on `template_posix.yaml:50-60`, `role-beams.md:66-74` and `role-autonomy.md:157-162`: my context lacked those files.

No throwaway repositories created.
