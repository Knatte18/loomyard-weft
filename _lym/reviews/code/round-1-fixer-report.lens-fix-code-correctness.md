```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of this round's change set.

No findings.

- **`startDescendantGate` and the new `runStandIn` branch:** I traced the holding tier invocation with `helperDescendantEnv` set. The descendant gets `helperEnv=gate` and its own record path, and `helperHoldEnv`, `helperDescendantEnv` and `GOFLAGS` are dropped. It keeps `helperCwdEnv` and `helperGoEnv`, which reach the tier through `gateEnv(os.Environ(), …)` (run.go:235). So it runs `test ./nested` over the prime with the stand-in, and its own stand-in records and exits without holding.
- **When `Start` fails:** the holder's record is already written and the stand-in exits 1. The test then fails at `descendant.standIn` after the `eventually` bound, which is a loud and correct failure.
- **The test fails with the defect in place:** the fixer's red check forced `exe.inherited = false` at run.go:212. The subtest failed at test_integration_test.go:1323 (descendant on slot-2, not slot-1) and at :1327 (two holders). With the code restored it passes.
- **Callers:** no signature changed. F3, F4 and F5 change only comments, and lint-comments and vet passed.

Tool calls made: none beyond my context. No throwaway repository was created.
