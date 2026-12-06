```yaml
lens: fix-consistency
outcome: reported
```

No findings. The remaining references to deleted test names are measurement records, which the rubric exempts as one-time reports.

Checks on the change set:
- **Goal-text twins:** the `report.md` outcome clause and the `docs/research/README.md` entry say the same thing. Both still end "no other ranked package has been acted on yet", which still holds.
- **`farm_integration_linux_test.go` doc:** the added refusal sentence matches the restored call order: outside a hub, farm off, no listen address, no token.
- **`farmrun_integration_linux_test.go` docs:** the `TestFarmFlowsOnOneLiveFarm` doc now names the slot setting. `checkNoListenerStartsWithoutBothFarmKeys` runs before `rig.pair`, which sets both farm keys again, so the keys it leaves set cannot carry into the flows.
- **`_lym/landing/summary.md`:** the bullets on `TestFarmBar`, `TestListenerDrainCause`, the listen refusals and the no-listener calls match the code as committed. The crash bullet now agrees with the commit messages the review cites.
- **Stale references:** the grep found no remaining `farmStartDue`, `farmStartRetry`, `stayLocalWithoutAFarm` or "unless its host is this machine" in `.go` or `.md` files outside the run records.
- **Test-name references:** the two deleted test names appear only in `docs/research/farm-build-store-timing.md` and in the measurement tables of the 2026-12-06 `report.md`, both timing records.

Throwaway repositories created: none.

Tool calls:
1. `grep -rn` over `.go` and `.md` files for the removed identifiers and the old `MayStartListener` doc phrase. My context held no search over the rest of the repository, which is where a stale twin would sit.
