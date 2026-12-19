```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fixer changed (`arm.go`, `wire.go`, `wire_seams_test.go`, the `arm.go` ratchet entry).

no findings

- **`armAt`, in-process pass:** the gate is set before `claimStart`, and `wire` sets it again over the same context. If `PassGate` reports false, neither call changes `network`.
- **`armAt`, pass in its own process:** a refusal at `refuseAtStart` or `claimStart` now returns without moving the process gate. A successful start moves it in `wire`.
- **`refuseBattenOwnDriverLLM`:** the merged condition gives the same result for all input combinations.
- **Tests:** the parent's runs show both failing with their gate call removed, `TestWire_PointsTheNetworkGateAtItsSlug` at tier0 and the start-claim row of `TestPassNetworkGate` at tier1. The tree was clean after the restore.

Extra tool calls: none.
