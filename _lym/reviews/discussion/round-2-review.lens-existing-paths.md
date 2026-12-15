```yaml
lens: existing-paths
outcome: reported
```

Task: the existing-paths lens. For each piece of state a decision introduces or changes, I traced the code paths that already write or read it.

**Paths traced, per decision**
- D5 and the sender's start path. `farmSSHCommand` sends `bash` and pipes `renderFarmStartProgram` on stdin (`internal/gatecli/farmssh.go:335-338`, `:483-484`). **Breaks**: under the forced command `lym farm entry <peer>`, sshd runs `entry` in place of `bash`. The record does not say what `entry` reads on stdin or how the sender's start changes.
- D5 and the SSH-transport forward session. `farmForwardCommand` runs `echo lymfarm-forward-ready; exec cat` (`internal/gatecli/farmssh.go:358`), and the listener waits for `ForwardReadyLine` (`internal/farmlisten/forward.go:23`, `internal/farmlisten/doc.go:24`). **Breaks**: the forced command replaces that client command.
- D3/D5 and the sender's package probe. `probeFarmPackages` runs a bash program over `farmSSHCommand` (`internal/gatecli/farmmachine.go:277-284`). **Breaks** under the forced command, and D5 says the sender's setup script "keeps its other steps, its hubs' OS packages among them".
- D5/D6 and forward ports with several senders on one farm user. Each sender's forward binds its own `gate.farm.listen` port on the farm machine's loopback, with `ExitOnForwardFailure=yes` (`internal/gatecli/farmssh.go:350-358`). `listen` is set per hub per machine (`internal/gateslot/template.yaml:89`). **Breaks**: nothing keeps two senders apart on that one loopback.
- D3/D4/D6 and stored pairings across a release restart. After a swap (`internal/farmserve/restart_linux.go:19`, `-swapped`), `serveStored` loads every file under `<install>/pairings/` and starts a dial loop for each, with no policy check (`internal/farmserve/serve.go:331-360`, `internal/farmserve/pairings.go:58-75`). **Breaks silently**: pairings stored today have no peer and no origin, and sit in the flat directory, not the per-peer one D6 introduces. The record says nothing about them.
- D6 own-user mode and the install directory and toolchain parent. The defaults are `lymdirs.FarmInstallDir` (`/var/lib/lymfarm`) and `lymdirs.FarmToolchainParent` (`/var/lib/lymfarm-toolchains`) (`internal/lymdirs/dirs.go:503,507`; `internal/farmserve/serve.go:175`; `internal/farmserve/launch.go:92`). Root creates both in the setup script (`internal/gatecli/farmssh.go`, step 4). **Breaks**: D6 places only the RAM root.
- D6 own-user mode and the start probes. `ProbeMachine` refuses on swap, on interop on, and on any mounted Windows drive (`internal/farmserve/probe.go:95-108`, `:191-208`). D6 keeps them all beside the new probe. **Survives as a guard**, but the record does not say what those probes demand of the operator's own daily machine. I leave the judgement to the handler; it is not a finding of this lens.
- D4 and the policy file. It is read per lease, and today's leases have no policy reader. **Survives**: it is a new reader.
- D9/D6 and the own-user install under `lymdirs.ReleaseInstallLockName`, the lock the listener's `lymrelease.Install` already takes. **Survives.**
- D7 and `FirstDialGrace`/`RedialGrace`. Both are listener-wide: `Redialing` and `AwaitsFirstDial` test `len(s.Farms) == 0` (`internal/farmlisten/state.go:171-184`). **Misread**: D7 applies them "for a listed peer", but the state says nothing per peer. Folded into finding 6.
- D8 and the status record. It sits outside the RAM root, so `ramRoot.sweep` never reaches it. **Survives.**

**Findings**

1. BLOCKING, design, `_lym/discussion/decision-record.md:105`. The forced command `lym farm entry <peer>` replaces the client's command on every farm-user login. That includes the SSH-transport forward session, whose command must print `lymfarm-forward-ready` and then hold. The listener waits for that line, so under `gate.farm.transport: ssh` it never sees the forward hold and gives the forward up. D5 says the farm-user server is reached "through the sender's reverse forward under `gate.farm.transport: ssh`" but does not say how `entry` serves the forward session. Evidence: `internal/gatecli/farmssh.go:344-358`, `internal/farmlisten/forward.go:22-23`, `internal/farmlisten/doc.go:24`.

2. MEDIUM, design, `_lym/discussion/decision-record.md:110`. The sender starts a farm today by running `bash` over SSH with the start program on stdin. That program writes `start-<hub>`, bootstrap-fetches a binary by digest and probes. Under the forced command this program never runs, and D5 does not say what `lym farm entry` reads on stdin, a pairing or a program, or how `gatecli`'s start path changes. Evidence: `internal/gatecli/farmssh.go:310-317`, `:333-338`, `:483-484`, `internal/gatecli/pair.go:945-960`.

3. MEDIUM, design, `_lym/discussion/decision-record.md:109`. D5 has the sender's farm setup script keep "its hubs' OS packages", but the sender learns which packages are missing through `probeFarmPackages`, a bash program sent over SSH as the farm user. The forced command replaces it, and the record names no new way to probe packages. Evidence: `internal/gatecli/farmmachine.go:272-296`.

4. MEDIUM, design, `_lym/discussion/decision-record.md:122`. Under the SSH transport, each sender's forward binds the port of its own `gate.farm.listen` on the farm machine's loopback, and the farm dials that loopback port. With several senders on one farm user, nothing keeps their ports apart. Two senders on the same port fail their forward (`ExitOnForwardFailure=yes`), or one peer's server dials the other sender's forward. D5 says only that the listener "judges the forward of each peer". Evidence: `internal/gatecli/farmssh.go:348-358`, `internal/gateslot/template.yaml:89`.

5. MEDIUM, design, `_lym/discussion/decision-record.md:140`. Septim's server takes a new release on its own, then restarts with `-swapped` and serves every pairing stored under `<install>/pairings/<hub>.json`, with no policy check before it dials. Those pairings come from today and carry no peer and no origin. D6 moves pairings into per-peer directories and D4 matches by origin, but the record does not say what a new-build server does with them: drop, refuse or carry over. Evidence: `internal/farmserve/serve.go:331-360`, `internal/farmserve/pairings.go:45-90`, `internal/farmserve/restart_linux.go:19`.

6. MEDIUM, design, `_lym/discussion/decision-record.md:142`. In own-user mode, D6 places only the RAM root. The server's install directory, where pairings, stores, releases and the handoff socket live, defaults to `/var/lib/lymfarm`, and its toolchain parent to `/var/lib/lymfarm-toolchains`. Root makes both in the farm setup script, which own-user mode lacks. A place under home is hidden by the runner's home mask, and a subordinate id cannot read the operator's 0700 directories. So the claims that "no root step runs" and that a run sees "its own tree, toolchain and stores" have no named directory behind them. Evidence: `internal/lymdirs/dirs.go:503,507`, `internal/farmserve/serve.go:175`, `internal/farmserve/launch.go:92`, `internal/gatecli/farmssh.go:258`.

7. LOW, consistency, `_lym/discussion/decision-record.md:171`. D7 applies `FirstDialGrace` and `RedialGrace` per listed peer, but the existing state answers them for the whole listener: `Redialing` and `AwaitsFirstDial` both require `len(s.Farms) == 0`. Once any peer is connected, no other listed peer counts as "expected" through them. Evidence: `internal/farmlisten/state.go:166-184`.

I created no throwaway repositories.

Tool calls:
1. Grepped `gatecli` and `farmserve` for SSH exec, start-program, bootstrap and stored-pairing symbols: the manifest lacked the callers of the sender's SSH start and the server's pairing restore.
2. Read `farmSSHCommand`, `farmForwardCommand`, the start call site, `pairings.go`, `serveStored` and `pair.go` around `renderInstallProgram`: these were the bodies of the paths the forced command and the restart reach.
3. Read `probeFarmPackages`, the `gate.farm.listen` default and the `ForwardReadyLine` readers: these were the package-probe and forward-port paths one hop past the manifest.
