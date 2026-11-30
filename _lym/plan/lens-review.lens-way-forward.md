```yaml
lens: way-forward
outcome: reported
```

Lens: way-forward. I checked every refusal, stop and recovery step the cards add, and whether the next step each names can succeed from the state it leaves.

**Findings**

1. **BLOCKING** (Card 8 `hub.lease`, Card 9 `RequestFarmLease`, Card 12 `acquireFarm`; D4, D17): an older farm makes every opted-in gate call hang.
   - The listener holds a farm whose Hello says protocol 1, which is any `lymfarm` from farm-core-connect, since D7's build match is a later part.
   - That farm's `dialer.serve` drops every frame other than Candidates (`internal/farmserve/dial.go:121-126`), so a `FrameLeaseRequest` is never answered.
   - `hub.lease` waits only for "the answer or `ctx`'s end", and `acquireFarm` and `RequestFarmLease` set no bound. The gate call waits forever instead of falling back.
   - No card checks `Farm.Protocol` (`internal/farmlisten/state.go:55`) against `farmwire.ProtocolVersion` before a lease. Card 9's version check compares only the gate call with the listener.
   - Way forward: refuse the lease, naming the farm's protocol and the pairing step, so the call runs locally.

2. **MEDIUM** (Card 8 `hub.lease`; D14, D17): a lease still queued when the farm connection is lost has no end.
   - The card ends every relay on a lost connection, but `hub.lease` waits only for an answer or `ctx`.
   - A request queued on the farm when the connection drops never returns, so the call hangs instead of falling back with the cause line.
   - No row of `TestRunRelay` or `TestSocket` reaches this case.

3. **MEDIUM** (Card 7 `runSession.run`, Card 11 "A result's refusal is the tier's refusal", Card 4 `RunAttempt`; D17): failures on the farm side become call-halting refusals with the wrong way forward.
   - The farm-side failures are a tar entry that leaves `tree`, an `InitEmpty` failure, a runner that does not start, a prebuild that fails because the farm has no `go` on PATH (D8's Go install is a later part), and a shell that cannot start in a rewritten dir.
   - Card 11 makes a result's refusal the tier's refusal, and `execution.report` halts the call on one (`internal/gatecli/run.go:778-780`).
   - The ways forward printed are the local ones: "fix the build" and "make the tier's dir an existing directory". The caller can fix neither, because the fault is the farm's.
   - D17 sends any failure before a run starts to a local run.
   - Card 7 does not say whether these failures come back as a refusal or as an empty `FrameRunEnd`.
   - Way forward: report farm-environment failures as no verdict, or as a refused run, so the tier reruns locally with a line naming the cause.

4. **MEDIUM** (Card 12 `ensureFarmListener` with `startFarmListener`; D4): a gate call can kill a draining listener mid-run.
   - `startFarmListener` ends a live listener whose address or token differs, through `runproc.EndRole` (`internal/gatecli/pair.go`, the `startFarmListener` body).
   - Card 12 now runs it from every gate call in an opted-in hub.
   - After a `gate.farm.listen` change, Card 9's listener starts draining. The next gate call then ends it at once, cutting its active runs, which costs every one of them a rerun.
   - Way forward: leave a draining listener running, and start the new one once it has exited.

5. **MEDIUM** (Card 9 drain bound; D4): the stated bound on a drain is false while leases are queued.
   - Card 9 says "a drain lasts at most the longest active run's timeout", and `Run` returns once no lease or run is active.
   - A lease already queued on the farm when the drain starts stays active until it is granted and its run ends. The queue can hold it far past any one run's timeout.
   - Way forward: a drain cancels leases not yet granted, which then run locally.

6. **MEDIUM** (Card 12 `runFarm`'s local rerun; D17): the local rerun does not carry `retryTier`'s marks, so the call's closing lines and ways forward are lost.
   - `retryTier` sets `retried.shortage`, `crash` / `RunnerCrash` and `pressureStop` on a rerun (`internal/gatecli/tierrun.go:553-560`).
   - `runEnd`, `unjudgedRuns.closingLine`, `failedRunLabel` and `stopsCall` read those marks (`internal/gatecli/run.go:207-227`, `run.go:357-367`).
   - Card 12's rerun runs "outside `retryTier`" and does not say it sets them.
   - So a farm crash followed by a local crash gives a plain "(exit 134)" label, with no runner-crash closing line and no "re-run the same command" way forward, and `--stop-on-fail` stops on a run that judged no code.
   - The plan names no row that pins the marks.

7. **LOW** (Card 9 `Run`): a socket listen that fails has no recorded cause or way forward.
   - Card 9 serves the unix socket "beside the TCP address once bound", but says nothing of a socket listen that fails, for example a path past 108 bytes or a directory without permission.
   - `State.BindCause` covers only the TCP bind, so `lym gate status` would show no cause and every call would fall back with no next step.

8. **LOW** (Card 5 `openRAMRoot` / `Run`): a failed mount stops the start naming the root, but with no way forward.
   - The start script's shortcut window shows only the error.
   - The way forward would be to run as root, or to free the mount point.

9. **LOW** (Card 13 `farmStatus` reasons): the down reasons name no next step.
   - "No live listener" and "no farm connected" do not say that the next gate call starts the listener, or that the operator starts the farm from its shortcut.
   - Only the bind cause carries a way forward.

10. **LOW** (Card 8 `hub.hold`): a refused second farm is not told why.
    - The second farm is closed after its Hello, with a Warn on the listener side only.
    - Its dial loop redials once a second, because the handshake succeeded, so it is not backed off. It is refused forever, and nothing on the farm side names the reason or the way forward.

**Per refusal: the next step, and whether it progresses**

| Refusal | Card | Next step | Progresses |
|---|---|---|---|
| Version mismatch between gate call and listener | 9 | local run | yes |
| No farm held | 9 | local run | yes |
| Listener draining | 9 | local run | yes |
| Busy below 4096 MB | 7 | local run | yes |
| Refused lease | 12 | local run | yes |
| Runner request that does not decode | 6 | no verdict, then local rerun | yes |
| Deadline (timeout plus twice the grace) | 11 | no verdict, then local rerun | yes |
| Low free space | 7, 11 | no verdict, then local rerun | yes |
| Cut connection | 12 | no verdict, then local rerun | yes |
| Buffer overflow | 8 | cancel; the client sees a lost run, then local rerun | yes |
| Remount refused | 5 | logged, start goes on | yes |
| Listener start fails | 12 | cause line, local run | yes |
| Older farm protocol | 8 | none | no (1) |
| Farm lost with a lease queued | 8 | none | no (2) |
| Farm-side environment failure | 7, 11 | halts the call | no (3) |
| Drain after an address change | 9, 12 | listener is cut by the next gate call | no (4) |
| Socket listen fails | 9 | none | no (7) |
| Mount fails | 5 | none named | no (8) |

Tool calls made: none; my context held every file needed.
