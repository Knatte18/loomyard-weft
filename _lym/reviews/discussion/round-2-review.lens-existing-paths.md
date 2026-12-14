```yaml
lens: existing-paths
outcome: reported
```

I traced the existing code paths that each decision's state meets (existing-paths lens).

Paths traced, per decision:
- **D8, `gate.farm.enabled`:**
  - Off: the record says the listener drains, and it does: the listener drains when `gate.farm.enabled` turns false (`internal/gatecli/farmdoc.go:127-128`). Survives.
  - On: no listener starts until the next `lym gate test`, which checks `farmcore.MayStartListener` with `FarmEnabled` (`internal/gatecli/run.go:224`). Survives.
  - The gate's placement reads the same key (`internal/gatecli/farmroute.go:159,188`). The pair, ssh and listen verbs refuse while it is false (`internal/gatecli/pair.go:185`, `farmssh.go:564`, `farm.go:142`), and their way forward names the same `lym config gate --set farm.enabled=true` from the prime that the view runs. Survives.
  - `gate` is a hub-wide module (`internal/configreg/configreg.go:173`), and the key's category is guard, not machine (`internal/gateslot/config.go`), so writing it from the prime goes through. Survives.
- **D8, the prime's `beam.gate_host`:** `gateHost` reads it up the board's project chain to the prime, through `dobbyengine.LookupGateHost` (`internal/gatecli/farmroute.go:322-353`). The picker lists the beams and tasks whose own value overrides it. Survives.
- **D8 and D10, hub-wide writes from a child with no strand name:** `hubWriteRefusal` passes an empty strand name in the prime (`internal/configcli/hubwide.go:78-104`). Survives, as D9's bound states.
- **D10, `beam.autonomy` setter:** the lock is `TrackedLockPath(location.AnchorPath(), autonomySetLockName)` (`internal/beamcli/autonomytoggle.go:110`). It is keyed only by the location, so when the setter is handed a location it still serialises against reed's button. Survives.
- **D10, `shuttle.tenting`:** the confinement category means only the default layer, written from the prime (`internal/configengine/layers.go:87-89,421`). Survives.
- **D6, the new worktree field in `gateslot.Waiter`:** a ticket from an older binary decodes without the field, which is tolerant (PATTERN-tolerant-records), and D6 states the pid fallback. Survives.
- **D9, a child registered under `HubOwner` and ended by a hub teardown or `EndSubject`:** `pairteardown` `EndSubject` (`internal/pairteardown/endsubject.go:40`) is the teardown the record names. Survives.
- **D9, a child registered under `HubOwner` and ended by `lym fabric anchor`:** `EndDobbies` calls `runproc.EndSparing(runProcDir, dobbyOwner(prime) = HubOwner, …, spare RolePush, RoleSync, RoleOrch)` (`internal/fabriccli/anchordeps.go:95-96,259-262`, `internal/fabriccli/anchor.go:469`). That ends every `HubOwner` record but those three roles, so a view child verb running in the prime is ended too. **Breaks**, and the record is silent.
- **D9, the child's runproc role:** D9 names no role for the child. The role list in `internal/runproc/record.go:29-68` is closed and `RoleBoardServer` is documented per owner. Whether the role is new or reused decides which `EndRole` and `EndSparing` spare lists hit the child. Unspecified; this is folded into the finding below.
- **D12, keeping the board server's role:** `RoleBoardServer` stays recognised for an older binary's record (`internal/runproc/end_test.go:601,645`, `internal/runproc/doc.go:9`). Survives.
- **D1, the server's own state:** the server registers in no hub's runproc, so the hub-level `End` and `EndSparing` paths cannot reach it. Survives.

Findings:

1. **MEDIUM, design, `_lym/discussion/decision-record.md:212`.** D9 registers each child verb in the prime under `runproc.HubOwner` and says only a run's `EndSubject` or the hub's teardown ends it. But `lym fabric anchor` also ends every `HubOwner` record except the push, sync and orch roles when it stops the prime's dobby. A view child that is mid-way through `lym config gate --set farm.enabled=…`, `lym config beam --set …` or `lym config shuttle --layer default --set tenting=…` (a hub-wide commit and push in `_bolt`) gets signalled partway through. D9 neither names the child's runproc role nor says whether anchor's spare list covers it.
   - Evidence: `internal/fabriccli/anchordeps.go:95-96` (`dobbyOwner` is the hub owner for the prime), `internal/fabriccli/anchordeps.go:259-262` (`EndSparing` on that owner), `internal/fabriccli/anchor.go:469` (spare list `RolePush`, `RoleSync`, `RoleOrch`), `internal/runproc/record.go:21-68` (the closed role set).
   - Fix: D9 names the role the child registers under. It then either has anchor's `EndDobbies` spare that role and states that the anchor waits on the child or lets it finish, or states that anchor ending a config child mid-write is accepted and why the write's commit stays whole.

Tool calls:
1. `internal/gatecli/farmdoc.go`, `internal/farmlisten`, the `gatecli` enabled readers, and the runproc function and role list: the manifest held no drain claim source and no runproc end paths beyond `EndSubject`.
2. Callers of `runproc.End`, `EndSparing` and `EndSubject`, and uses of `RoleBoardServer`: to find every existing path that ends a `HubOwner` record.
3. `internal/fabriccli/anchordeps.go:245-268` and `internal/tendercli/deps.go:105-120`: to see which owner anchor and tender end.
4. Grep for `func dobbyOwner` and the `EndDobbies` callers: to find the spare list (`internal/fabriccli/anchor.go:469`).
5. Grep for the `dobbyOwner` definition: to confirm it maps the prime to the hub owner (`internal/fabriccli/anchordeps.go:95-96`).

I created no throwaway repository.
