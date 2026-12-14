```yaml
lens: fix-claims
outcome: reported
```

Task: fix-claims check of the F24 change to `_lym/plan/07-hubview-action-runner.md`.

**MEDIUM**: the `childEnv` bullet, on the added sentence "`gateslot.FarmRunEnvNames` returns the names of the variables a farm run sets on its commands".

The sentence is broader than the intended set, and the card no longer says which names the function returns.

- A farm run sets far more on its commands than the three intended names.
  `internal/farmserve/runner.go:184-205` sets `PATH`, `SHELL`, `LANG`, the home settings, language settings, `gaterun.EnclosingGateEnv`, `farmwire.RunEnv`, `JUnitFileEnv`, `ResultsConfigEnv` and `lease.InheritEnv`.
- Read literally, `childEnv` would drop `PATH` and `HOME` from the operator's child.
- The old text named `farmwire.RunEnv`, `farmwire.JUnitFileEnv` and `farmwire.ResultsConfigEnv`. The fix removed all three, so the implementer has to guess the set.
- Suggested wording: "`gateslot.FarmRunEnvNames` returns `farmwire.RunEnv`, `farmwire.JUnitFileEnv` and `farmwire.ResultsConfigEnv`, so hubview imports no `internal/farmwire` (PATTERN-gate-farm)."

The other claims hold. `TestFarmRunRoute` checks direct production imports and admits `internal/gateslot`, which already imports `farmwire`, and hubview already imports `gateslot`. The ImpactSummary addition matches the new Create target.

Tool calls:
- Read `internal/farmserve/runner.go:175-234`, because my context held only grep hits for it, not the full set of variables a farm run sets.
