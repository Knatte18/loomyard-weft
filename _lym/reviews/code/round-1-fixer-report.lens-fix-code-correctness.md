```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the round's code changes.

**Findings**

1. **LOW**, `lymnet/farmserve/units.go`: the new reload in `Keep` leaves one start path trusting a limit that systemd may not have loaded.
   - **Trigger:** the unit file is written, `daemon-reload` fails in `lym peer start`, and a later start goes through `UnitStarts.OwnUserServer` without another `Keep`.
   - **What happens:** `lymnet/farmserve/unitstarts.go` still passes `AheadOfUnitFlag` on `s.Units.limitsSwap(netdirs.OwnFarmServerUnitName)`, which reads only the file. It ignores the `state.NeedDaemonReload` it already holds from `unitState`, then calls `Start` on the stale loaded unit.
   - **Scope:** `Keep`'s only caller is `keepAndStart` in `internal/peercli/start.go`. The next `lym peer start` does reload, and the failed one reported an error, so this is narrow.

No other findings:
- **Farm key:** every `farmKey` construction sets `hub`, and it matches on both the tailnet path and the `Dial` path.
- **`sendingHub`:** its one caller is updated.
- **F7 wake:** it does not block and takes no lock that `takeFrame` holds.
- **F9 bound:** the five tries per hub fit the new burst.
- **Twin-hub test:** it fails with `hub` dropped from the keeper's key, as the parent's red-check showed. It does not reach the hub-name match in `sendingHub`, which only runs on the `Dial` path.

**Tool calls**
- One `sed` read of `lymnet/farmserve/unitstarts.go` and `internal/peercli/start.go`: my context had neither the unit start path nor `Keep`'s caller.

No throwaway repositories created.
