```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1 and F2 fixes against their surroundings.

Sets left unchecked: none. The F1 and F2 grant statements are both covered.

No findings.

- **F1:** all five stencils with "A hub so listed takes the write from the run" now carry the `creel` exception.
- **F2:** every statement of the run's grant that the review named has the exception. The only tests asserting the warning string were updated (from the parent's earlier search and the passing gate).
- **Other mentions of the key:** the remaining hits cover task creation only, the key's definition, or what `sandboxhub` decides (`docs/overview.md:427`), so none needs the exception.

Outside this fix, and so not a finding: the refusal at `internal/configcli/hubwide.go:85` suggests listing the hub in `creel.sandbox_hubs` even when the module being written is `creel`, which listing would not permit.

Tool calls:
1. `git grep` for grant wording: failed on an invalid pathspec, so it read nothing.
2. `git grep` for hub-wide refusal statements without the key name: the context's search matched only `sandbox` wording.
3. `git grep` for the key and grant wording, rerun after the edits: the context's search predates the changes.
