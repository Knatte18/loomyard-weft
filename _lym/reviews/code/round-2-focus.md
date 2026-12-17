---
round: 2
focus:
  - "Importers compiled across modules: `importersOf` in internal/gatecli/changereach.go, `DependentPackages` in internal/impactset/dependents.go and the callers in internal/gatecli/scope.go. When a package under the nested `lymnet/` module changes, which of its importers in the root module (internal/gatecli, internal/farmserve, cmd/lym) does the vet run compile, for a key of scope own, a low-risk key and the card key?"
  - "Red-first in a nested module: `redFirstCall.run` in internal/gatecli/redfirst.go, `goModuleOf` and `isModulePackage` in internal/gatecli/gomodule.go, the target handling in internal/gatecli/tiers.go, and internal/testreach `ChangedTests`. For a changed test under `lymnet/`, from which directory is it run, how is its package spelled, and do the reported failing test names match what the judge expects?"
  - "Other places that assume one Go module: search the gate and impact-set code the diff touches or relies on (internal/gatecli, internal/impactset, internal/testreach, internal/loomshed) for paths that list, spell, run or scan packages from the worktree root only, and settle whether each still covers the packages under `lymnet/`."
---

The two gate areas above are where a change of behavior is expected next; the third entry asks whether the same assumption sits elsewhere.
