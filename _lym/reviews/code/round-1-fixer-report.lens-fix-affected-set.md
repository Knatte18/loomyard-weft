```yaml
lens: fix-affected-set
outcome: reported
```

Task: check, for F1 and F2, that the fix covers every site under the same key.

No findings.

- **F1 (load-time fan resolution):** The non-test references to `plan.lenses` / `planLensesKey` / `Plan.Lenses` number about 20. Only `tapestry.go:269` is a load-time validation site, and it now covers the key. The other sites are consumers: `plan.go:130-133`, `twill.go:78`, `shedrecipe` and comments. The Plan-Write refusal in `twill.go` stays as intended. `tapestry.yaml` and `template.yaml` default `lenses` to `twill-plan` and `twill-discussion`. `twill-plan` is a fan in the stack's `lenses.yaml` (named in `plan_test.go:373`). The two-package gate passed. The `tapestry.plan.lenses` fixtures I found in other packages, such as `configreg_test.go:408`, set `""`, which `ValidateFanKeys` skips.
- **F2 (way forward text):** `entries_planwrite.go:112` is the only message that tells the operator where to set `tapestry.plan.lenses`. No other message names `tapestry.yaml` for this key.
- **Left unchecked:** none.

Tool calls:
1. grep of non-test Go for `plan.lenses`, `planLensesKey` and `Plan.Lenses`: my context lacked the full reference set for both findings.
2. grep for `lenses:` fixtures across Go and yaml files: my context lacked fixtures outside `loomengine` and `shedrecipe`, which the gate did not cover.

I created no throwaway repositories.
