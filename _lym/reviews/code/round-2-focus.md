---
round: 2
focus:
  - "internal/impactset (deriveTargetSet in targets.go, eachGoFile and embedAssetTestPackages in assets.go): when a Go file the embed scan reads cannot be read or parsed, what does DeriveChangedTargets return, and can the gate call that receives it still go on? Compare with how deriveTargetSet treats its other unreadable inputs, check which file names the scan reads against the ones go/build ignores (leading `_` or `.`), and check that the doc comments and a test match the behaviour."
  - "Descriptions of the narrowed (scope own and low-risk) set: a package whose tests name a changed embedded file's variable now joins the changed packages. Do the stderr line in internal/gatecore/scope.go, the ScopeOwn doc in internal/gateslot/tiers.go, the doc comments in internal/gatecli/scope.go, the low-risk narrowing comment in internal/gateslot/template.yaml and docs/overview.md agree with the wording in internal/gatecli/doc.go and with the code, and does any test pinning that stderr line still match it?"
---
