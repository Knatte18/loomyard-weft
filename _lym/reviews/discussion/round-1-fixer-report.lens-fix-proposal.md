```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out (lens fix-proposal).

**Findings: one.**

**MEDIUM: D5, the "Goes" paragraph on `ReconcileRefusesUnreachableOrigin`, and the kept step `CheckoutRefusesUnreachableOrigin` (F7).** The kept checkout step does not hold the no-fork refusal that reconcile relies on, so the reason given for dropping the reconcile step is wrong.

- **Changed text:** "So does `ReconcileRefusesUnreachableOrigin` … reconcile finds the records branch through the same function as checkout, `resolveWeftBranch`."
- **What the code does:** Checkout never reaches `resolveWeftBranch` when origin is unreachable.
  - Its target read runs first: `readTarget` calls `refuseTargetAnchorChange`, which calls `targetWeftTip` (`internal/fabricengine/checkout.go`).
  - `targetWeftTip` makes its own `remoteHeadTip` probe and returns that error. The doc comment on `refuseTargetAnchorChange` says the error is "raised before anything is switched".
- **Concrete case:** Change `resolveWeftBranch` (`internal/fabricengine/weftbranch.go`) to return `false, false, nil` when its origin probe fails.
  - Checkout still refuses in `targetWeftTip`, so the kept step passes.
  - Reconcile, through `runWeftBranchResolve` in `internal/fabricengine/runners.go`, is told the branch does not exist and forks a records branch. That is the W case F7 was raised for, and no test D5 keeps catches it.
- **What follows:**
  - The shared-function fact is true, but it does not support dropping the reconcile step.
  - The rationale sentence "so this package's push flow does" holds for checkout only.
  - The reconcile step is the one that exercises `resolveWeftBranch`. Either keep it in the flow too (or in its place), or state the loss without the shared-function reason.
- **Not run:** this comes from reading the code; I did not break it and run the tests.

For the other proposals (F1 to F6 and F8 to F11) I built no case that breaks them.

**Tool calls**
- One call, reading `internal/fabricengine/checkout.go` 45-204, `weftbranch.go` 60-80 and `runners.go` 250-285. My context held only grep lines and the later part of `checkout.go`, not the order of its reads.

No throwaway repository was created.
