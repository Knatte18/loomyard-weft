# Farm core: lymfarm, the farmwire protocol, the farm dialling a hub listener, pairing's command and the gaterun move

`farm-core-connect` · Task · feature, gate, process, cwd, deploy, pattern · draft

Decision record: [Sketch](decision-farm-core-connect.md)

Depends on: [`gate-disk-retention`](design-gate-disk-retention.md), [`gate-runs-low-cpuweight-scope`](design-gate-runs-low-cpuweight-scope.md), [`board-readme-views`](design-board-readme-views.md)

Filed from the Sketch `remote-gate-farm`.

Takes: The record, plus D7's frozen-handshake clause, which this part fixes for good: the token proof and a hello naming the server's build id (the SHA-256 of its own lymfarm binary) and protocol version, and the shape of the update frames and of D2's handoff message, frozen so no later build changes them; the provisioning facts of D8 travel after the frozen part. Of D1 it builds every clause: the gaterun move (child, watchdog, memory guard, process cap, tier memory cap lines, stray-file check, prebuilt lym and the run of rendered commands, moved whole by rename from internal/gatecli), the executor seam under the tier attempt with its local form, cmd/lymfarm with CGO_ENABLED=0 and its serve mode, the lym gate farm subtree with pair and listen, and the install step in tools/deploy writing lymfarm before lym (lym itself keeps CGO_ENABLED=1 for quarry). Of D2: pair's refusal while gate.farm.enabled is false, the token file, the kept lymfarm under its SHA-256 in the hub's farm directory, the candidate seam, the pasted PowerShell command with the shortcut and a start script that writes the pairing and execs the installed server, and the server's exclusive lock in the install directory, taken before anything else (a start finding it held exits naming the running server until farm-pair-bootstrap adds the handoff). Of D3: dialling every candidate in turn with name resolution at each dial, the 1 s to 30 s redial backoff, one held connection per caller, run-id multiplexing, the 64 KiB frame cap and the 5 s heartbeat with its 15 s silence; the 8 MiB per-run buffer is farm-tier-run's. D5 whole. Of D6: both keys in the gate module's ConfigSpec, pair writing 0.0.0.0 and a free port, the listener's bind-failure cause naming pair, pair picking a new port when the written one is held, and the farm slot count in the hello. The listener registers in internal/runproc under the hub's owner with a new role, as the Constraints ask; the rest of D4 is farm-tier-run's. Every path the Constraints list is named in internal/lymdirs here. D21: the run files the board note for the Septim trial.
Delivers: lymfarm built and installed beside lym; lym gate farm listen holding one authenticated, heartbeated connection with a farm that dials it over loopback, closing on a wrong token, a reflected challenge or a bad MAC; lym gate farm pair printing the command and writing gate.farm.listen; gatecli's tier attempt running through internal/gaterun behind the executor seam's local form, with no change in behaviour; PATTERN-cli-cobra naming cmd/lymfarm; the D21 board note.
Exports: internal/farmwire's frames, proofs, session keys and connection mux (the frozen handshake); internal/gaterun's attempt API, which the farm runner calls in farm-tier-run; the executor seam interface in internal/gatecli; the gate.farm.enabled and gate.farm.listen keys; the internal/lymdirs farm paths; the runproc listener role.

The part changes these packages:

- internal/gaterun (about 700 changed lines)
- internal/gatecli (about 900 changed lines)
- internal/gateslot (about 120 changed lines)
- internal/farmwire (about 1200 changed lines)
- internal/farmserve (about 700 changed lines)
- internal/farmlisten (about 700 changed lines)
- cmd/lymfarm (about 100 changed lines)
- internal/lymdirs (about 120 changed lines)
- internal/runproc (about 20 changed lines)
- tools/deploy (about 80 changed lines)
