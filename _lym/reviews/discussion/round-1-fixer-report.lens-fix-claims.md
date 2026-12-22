```yaml
lens: fix-claims
outcome: reported
```

Task: check the claims the fix made against the code at HEAD (lens fix-claims).

**1. MEDIUM. D5 Goes list: "So does `ReconcileRefusesUnreachableOrigin` …: reconcile finds the records branch through the same function as checkout, `resolveWeftBranch`."**
- Summary: both verbs do call `resolveWeftBranch`, but the kept checkout step never reaches it with origin unreachable. The sentence therefore gives a false ground for leaving the reconcile refusal unreplaced.
- Evidence:
  - Checkout first reads `FieldCheckoutTarget` (`internal/fabriccore/checkout.go:94-98`).
  - `readTarget` calls `refuseTargetAnchorChange` (`internal/fabricengine/checkout.go:183`), which calls `targetWeftTip`.
  - `targetWeftTip` has its own `remoteHeadTip` probe, and its error becomes `TargetErr`. The checkout stops there, before `runRecordsSwitch` calls `resolveWeftBranch` (`checkout.go:226`).
  - The comment on `refuseTargetAnchorChange` says so: "An unreachable origin is the error the switch itself would hit, raised before anything is switched."
- Concrete case: if `resolveWeftBranch` returned `exists=false` on a failed probe, reconcile would fork a records branch while `CheckoutRefusesUnreachableOrigin` still passed. That is risk W with no test.
- Consequence: the reconcile step has to be kept, or its loss stated as an accepted gap without this reason.

**2. LOW. D5 rationale: "Neither holds the refusal to fork a records branch while origin is unreachable, so this package's push flow does."**
- Summary: this overstates in the same way. The push flow would hold the refusal for checkout only, not for reconcile.
- Evidence: as in finding 1.

**3. LOW. D4, `TestCancelUnderWay`: "A cancel wrongly read as under way makes a live batten read as not alive, which skips the busy refusal."**
- Summary: this is true only for a run that dobby drives between passes. A batten with its own live record reads alive before the cancel is asked about.
- Evidence:
  - `registeredBattenAlive` returns true on `hasRole(records, runproc.RoleBatten)` before it calls `t.cancelling(slug)` (`internal/pairteardown/teardown.go`).
  - In `driverChecksSkipped`, the reading skips the quiet wait only after a Finalize Done (`internal/pairteardown/skip.go`, the `if landed` branch).
- The risk U and the decision to keep the test still hold.

These claims hold:
- D3 step 4: the merge into the task branch before the lock.
- D4: the package's tests install no dropper but that test's fakes.
- D7: the coverage figures, and the reach of `CodeTipReadKept` and `TakeoverSlugs` from the kept `internal/pairteardown` tests.
- D9: `SeedDropped` is set in `replay.go`, and `Dropped` takes `classes.Seed` on its own.
- D10 and D11: the length entry.
- D12: `--slug`, the filter, and `measured` against `start`.

Throwaway repositories created: none.

Further calls:
- Read `checkout.go`, `runners.go` and the core checkout rule. My context lacked the order of the target read and the switch.
- Read the end of the replay verdict in `replay.go`, and searched `internal/fabriccli` for `ReadRun` callers. My context showed only the `SeedDropped` line.
- Compared the `codetipread.go` blocks in two saved coverage files. My context had only percentages, and the blocks are identical.
