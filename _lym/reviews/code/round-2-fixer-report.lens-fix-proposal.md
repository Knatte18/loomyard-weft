```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposal that the fixer carried out for F1 (the unchecked-rename-tool warning).

**LOW: the template comment promises a warning in a case that is refused**

- **Changed text:** `internal/languageconfig/template.yaml`, the `rename_checks` comment: "the empty list runs no check, and such a batch goes ahead with a warning that the tool was not checked".
- **Problem:** the sentence has no condition on `language.rename_tools` listing a rule. The proposal asked for exactly this unconditional wording.
- **Concrete case:** the template default has both lists empty and the plan has a symbol pair. `CheckRenameTooling` refuses the batch (`len(rename.Tools) == 0` returns `ErrRenameToolMissing`), and `RenameCheckNotice` returns "".
- **Evidence:** line 2 of the same file says "the empty list means no tool, so a plan with a symbol Rename pair is refused". `doc.go` got the condition ("When language.rename_tools lists a rule, …"), but its twin in the template did not.
- **Related:** the added sentences in `docs/python-hub.md` and `contracts/specs/loom-plan-spec.md` are also unconditional. Their surrounding text already covers the no-tool case (the spec) or assumes rope is listed (the guide), so only the template reads wrong on its own.

I found no other case where the proposal is wrong. The Master stencil attaches no stop or action to `begin-batch` warnings, so the added entry in `warnings` breaks nothing there.

No throwaway repositories were created.

Tool calls:
- `grep -n -i warning contracts/stencils/webster/webster-template-master.md`: checked how Master treats envelope warnings, since my context held only one clipped line of that file.
