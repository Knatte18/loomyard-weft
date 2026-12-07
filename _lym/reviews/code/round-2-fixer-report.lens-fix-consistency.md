```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1 change set (the unchecked-rename-tool warning).

**1. MEDIUM: the new empty-`rename_checks` sentence leaves out that a rename tool must be listed**

- **Changed text:** `internal/languageconfig/template.yaml`, the `rename_checks` comment: "the empty list runs no check, and such a batch goes ahead with a warning that the tool was not checked".
- **What is wrong:** "such a batch" means any batch holding a symbol Rename pair. With the template defaults, where `rename_tools` and `rename_checks` are both empty, that batch is refused and gets no warning.
- **Evidence:**
  - `CheckRenameTooling` returns `ErrRenameToolMissing` when `len(rename.Tools) == 0`.
  - `RenameCheckNotice` returns `""` in that case.
  - The `rename_tools` line directly above says "a plan with a symbol Rename pair is refused".
  - `doc.go` carries the qualifier ("When language.rename_tools lists a rule, ..."), but its twin in the template does not.
- **Same gap, milder:** the new sentence in `contracts/specs/loom-plan-spec.md` ("the batch goes ahead with a warning") has no qualifier either. The line about an empty `rename_tools` list two lines above partly covers it. `docs/python-hub.md` reads correctly, since its context has the tool set.

I found no other disagreement in the Master stencil's `rename_tool_missing` rung, the `warnings` handling, `docs/overview.md`, the `env.yaml` comment or `_lym/landing/summary.md`.

Tool calls:
1. Grep and span of `webster-template-master.md`: my context had only a truncated line of its rename rung and nothing on how it handles `warnings`.
2. Grep of `docs/overview.md`, the package docs, `webstercli` and `env.yaml` for rename-tool wording: my context did not show these twins.

I created no throwaway repositories.
