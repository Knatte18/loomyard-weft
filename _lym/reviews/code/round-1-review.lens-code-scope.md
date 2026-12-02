```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points and the record's added entries.

**Decisions (the goal points under `## Goal`, plus the added entries)**
- G1: at each connect, the caller reads the build id of the `lymfarm` beside its `lym` and sends that binary when the ids differ. Built by C1.
- G2: a pending update grants no new request of any caller. Built by C4 and C6 (`begin` → `holdForUpdate`, blocked callers closed when the update ends).
- G3: no run is granted to a caller of another build id. Built by C3.
- G4: once no run is active: write, `--probe`, keep the old binary as the previous one, re-exec with the same pairings. Built by C6, C7, C8 and C11, with C5 as a forced part.
- G5: the previous binary stays until the new server has connected once. Built by C9.
- G6: a new server whose start probes fail execs the previous binary. Built by C8 (`restorePrevious`) and C11 (`-test-fail-start` seam).
- G7: a failed probe leaves the farm down for that caller, with the cause, until the caller's build changes. Built by C3 (`refuseRuns`), C6 (`swap` records the refusal), C2 and C10.
- G8: at most one update per 10 minutes. Built by C6 (`updateRefusal`, `closeAt`) and C10 (the swap time is kept across restarts).
- Added entry "Septim recordings for D9, D11 and the stand-ins": nothing builds it. It amends D9, D11 and the stand-ins of other parts, and asks nothing of D7, so there is no finding.
- Added entry "Septim runs Ubuntu 26.04": nothing builds it, for the same reason (D8/D9 apt targets of other parts). No finding.

**Changes**
- C1: `farmlisten/update.go`, the `provision.go` hook, `Options.FarmBinary` and the `gatecli/farm.go` wiring through `selfexec.FarmBinary` → G1.
- C2: `farmlisten` `DownReason` and the `relay.go` reorder (the down cause comes before the protocol mismatch), the `Farm.Down` doc and the `state_test` row → G7. The farm reads as down with the cause even when it speaks another protocol.
- C3: `farmserve/connection.go`: `mismatch`, `requestUpdate`, `refuseRuns` and the lease refusal → G3 and G7.
- C4: `scheduler.go` `holdForUpdate`, `endUpdateHold`, `draining` and `signalWatchersLocked`, plus the `scheduler_test` row → G2.
- C5: `provision.go` `enterProvision`, `holdProvisions` and `releaseProvisions` → forced by G4. A re-exec would cut an in-flight install short. Not named in D7, but the swap needs it to be correct.
- C6: `farmserve/update.go`: the `updater` (begin, receive, await, giveUp, leave, swap, probe), `maxUpdateBytes` and the leftovers sweep → G4, G7 and G8.
- C7: `restart_linux.go` and `restart_other.go` → G4.
- C8: `serve.go` `serveHeld`, the swapped start and `restartAs` after the lock is released, and `restorePrevious` → G4 and G6.
- C9: `dial.go` `d.updates.connected()` and `updater.connected` → G5.
- C10: the `update.json` record and `forgetRefusedUpdate` at a start (`serve.go:228-231`) and at a joined handoff (`handoff.go:184-185`) → G7 and G8. The clearing on start and handoff traces to no decision (finding 1).
- C11: `cmd/lymfarm/main.go`: the `-swapped` flag, `Args`, the `-test-fail-start` test seam and the doc → G4, G6, and the D7 acceptance criterion.
- C12: `farmwire` doc, the `SwappedFlag` constant and the `ProvisionState` doc → forced by G4. The handoff to another build needs a fixed flag. The frame shapes are unchanged.
- C13: `lymdirs` `FarmUpdatePrefix`, `FarmUpdateRecordName` and the `FarmInstallDir` doc → forced by C6 and C10 under the constraint that names paths in `lymdirs`.
- C14: the `runsession_integration_linux_test.go` `leaseThrough` split → forced by the C6 tests.
- C15: the `farmlisten/doc.go` and `farmserve/doc.go` Update sections, and the `update_integration_linux_test.go`, `update_test.go` and farmlisten `update_test.go` tests → forced by C1–C11 and the acceptance criterion.

**Findings**

1. MEDIUM · scope · `internal/farmserve/serve.go:228-231`, `internal/farmserve/handoff.go:184-185`, `internal/farmserve/update.go:89-96`
   A start from the shortcut, or a pairing handed over, clears a refused build, so the same failed build is probed and possibly swapped in again. D7 says a failed probe keeps the farm down for that caller "until the caller's build changes". The diff adds a second lifting condition, a server start or a handoff, that no decision licenses. `summary.md` lists it under "Design decisions" as the writer's own choice, and no `Pattern-Departure:` trailer covers it.
   Evidence: `decision-record.md`, D7 ("A probe that fails keeps the old binary, and the farm reads as down for that caller with the cause, until the caller's build changes"); `serve.go:228-231`; `handoff.go:184-185`; `summary.md` "A refusal lasts until the caller asks for another build. A start of the server, or a pairing handed to a running one, also clears it."
   Fix: either drop the clearing on start and handoff, so a refusal lifts only for another build, or defer to the parent to record the call as an added entry.

No other change is unrequested, and every goal point is built by at least one change.

Tool calls: none. No throwaway repository was created.
