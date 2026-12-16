```yaml
lens: fix-way-forward
outcome: reported
```

fix-way-forward lens: I checked that each way forward the round-3 fix introduced can be carried out and leads somewhere.

no findings

- **Language fact-set contract test (D3, `tier0`):** reachable. A test in `cmd/lym`'s own package can call the builder that reads `langtable.Shipped()` and compare it with the module's exported named sets. Comparing the exported kind lists with `langtable.ToolchainKinds()` and `langtable.DependencyKinds()` needs only those exported lists.
- **Job stand-in in the starter package (D3/D4):** reachable. Module tests and lym's contract test import the starter directly, which D4 and D5 allow. Today's `farmkit`, which moves to the plain package, starts its listener in-process with no exec, so it does not need the starter.
- **Release tests kept in lym with `lymbin` (D3, D5, D16 criterion):** reachable. `lymbin` builds the `lym` that `quarry probe` runs, and the peer service is a `lym farm` mode.
- **Key change parks ports (D8, new criterion):** reachable through D12's pending offer under an approved name with other keys, or through `--offer`. With every port parked, the existing no-free-port refusal still names a reboot, and after it the approval goes through. A key change moves the ports, so the `forward` recheck ends the old key's forward session.

Tool calls: one grep of `internal/testkit/farmkit/farmkit.go` for process starts. My context did not show whether `farmkit` starts processes, which decides whether the plain package would need the starter package.

Throwaway repositories created: none.
