```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposed changes (F1–F5) as the fixer carried them out.

**Findings**

1. **LOW**: F3, the new `DownReason` text in `lymnet/farmlisten/state.go` (and its `NoFarm` row).
   - It says `lym farm --probe -own-user`, run from a shell, "lists every failed start probe".
   - Without `-ahead-of-unit`, the probe reads the swap limit of its own cgroup (`lymnet/farmserve/probe.go:247`, `opts.AheadOfUnit` case against the default).
   - `modes.go` says a server started through its systemd unit is limited by the unit, so the probe should read no swap limit of its own cgroup.
   - So on a swap-on own-user machine, the operator's shell probe can name a swap failure that the unit-run server does not have.

2. **LOW**: F1, the `# Hold` section of `lymnet/farmlisten/doc.go` and the new sentence in `docs/gate-farm.md`.
   - Both say a held hub's further run is refused with a refusal that names the restart.
   - With a lease held between two runs, `activeRuns()` is 0, so the hold answers at once and `holdSentRuns` ends the hub's farm connections.
   - `serveClient`'s `case <-relay.farm.lost` then refuses with "the connection to the farm on … was lost before the run started".
   - A follow-up asked after that moment never gets the restart wording. The same applies to a lease still queued when the connections end.

F2, F4 and F5: no findings.

Tool calls:
- One grep of `lymnet/farmserve/probe.go` and its neighbours for the `AheadOfUnit` and swap probe handling; my context did not hold `probe.go`.

No throwaway repository was created.
