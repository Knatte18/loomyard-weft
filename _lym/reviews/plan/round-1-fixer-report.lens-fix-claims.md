```yaml
lens: fix-claims
outcome: reported
```

No findings of BLOCKING severity; one MEDIUM and one LOW.

Task: check the claims the fix added or rewrote against the code at HEAD (lens fix-claims).

**MEDIUM — card 7, Queue report paragraph.** The fix says `connection.queueReport` keeps only the `Holders` and `Queued` entries "whose key starts with `<peer>/`", taken from "the scheduler's report".
- The report cannot be filtered by key: `farmwire.QueueHolder` (`internal/farmwire/runmessages.go:226-236`) has no caller key. It holds only `RunID`, `Worktree`, `Tier`, `Priority`, `Since`, `Slots` and `ExpectedSeconds`.
- `scheduler.report()` (`internal/farmserve/scheduler.go:366-379`) takes no argument, and it builds the report from `s.holders` and `s.queue`, which are the only places the caller key exists.
- `scheduler.report` is not in card 7's Edit list. The fix added `scheduler.measure` there but not `report`.
- So `connection.queueReport` has nothing to filter. The same gap hides "slots other peers hold", which also needs per-peer holder slots.
- The plan needs `internal/farmserve#scheduler.report` in the Edit list, changed to take the peer's key prefix, or a new scheduler method that does so.

**LOW — card 7, `farmServeOptions` bound.** The claim that `-test-root` "sets the other test-only paths too" holds (`cmd/lym/farm.go:315-326`). That block also sets `StandIns`. However, `-test-backoff` and the probe flags at lines 278-288 take effect without `-test-root`, so "only when `-test-root` is also given" is a new gate that the flag parse does not enforce today. The Intent already says the flag is ignored without `-test-root`, so no text change is needed. The implementer must apply the check after parsing, as lines 315-326 do.

**Claims verified, no finding:**
- Every `farmkit.ProbeFlags` caller I read passes `-test-root`. I read `farmserve/update_integration_linux_test.go:123-125`, `farmserve/probe_integration_linux_test.go:139` and `:179`, `farmserve/ramroot_integration_linux_test.go:46`, and `gatecli/farm_integration_linux_test.go:282` and `farmrun_integration_linux_test.go:318`. I did not read `farmserve/handoff_integration_linux_test.go:42`, `gatecli/pair_integration_linux_test.go:133` or `farmlisten/server_linux_test.go:45` this pass, but your context showed `-test-root` in each of those argvs.
- The farm user's key line is `restrict,port-forwarding <key> lymfarm`, with no `command=` (`internal/gatecli/farmssh.go:298`).
- `offersSlots` compares the Hello's farm-wide `Slots` (`farmssh.go:506`).
- `renderFarmStartProgram` and the log path use `FarmStartScriptPrefix` + `Hub` and `FarmStartLogSuffix` (`farmssh.go:315`, `:498`).
- `hubforge.Hub.Path` exists (`internal/hubforge/hub.go:206`), so `HubOriginURL(rig.hub.Path)` is callable. Hubforge seeds the prime's origin from a local bare repo path (`hub.go:140-147`).
- `farmRig.machine` is set from `machinename.Name()` (`internal/gatecli/farmrun_integration_linux_test.go` `newFarmRig`).
- `farmRig.startServer` orders the flags `sharedFarmFlags`, `ProbeFlags`, then the caller's flags, so a later `-test-policy` wins.
- A grep of `internal/machinename/*.go` (non-test) for `Getenv` and `LookupEnv` found no environment override.

**Tool calls (4 of 6; no throwaway repositories created):**
1. Read `cmd/lym/farm.go:250-340`: your context lacked `farmServeOptions`.
2. Read `farmssh.go:294-300` and `:500-510`, and grepped `QueueReport` in `farmwire`: your context lacked the authorized_keys line, `offersSlots`, and the `QueueReport` shape.
3. Grepped `QueueHolder` in `farmwire`, `QueueReport` and `report()` in `farmserve`, and `Hello` in `dial.go`: your context lacked whether holders carry a caller key and how the report is built.
4. Grepped `Getenv` in `machinename`, and read `hubforge.Hub` and its origin setup: your context lacked those facts.
