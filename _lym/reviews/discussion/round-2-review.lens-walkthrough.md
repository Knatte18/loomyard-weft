```yaml
lens: walkthrough
outcome: reported
```

Task: the walkthrough-lens fork review. I ran each decision end to end with one concrete case, starting from the data each step actually receives.

**Walkthrough list**
- D1, case: Neve and Septim approve each other, then Septim revokes Neve. No new lease is met, because the server rereads the policy file. The Bound is not met: the revoked key still opens a session with `ssh -N -R` without running its forced command (W1).
- D2, case: Septim offers to Neve and Neve approves, both trusting one release key. Met.
- D3, case: a hub with `gate.farm.ssh` set to Septim's farm destination, carried over. Not met: nothing maps that destination to a D1 peer name, so the approval check has no key to look up (W4).
- D4, case: on Septim, `approve neve --hubs <origin> --slots 1`, then `serve off`. Met, provided the pairing gains an origin field (`Pairing` holds only `Hub` today).
- D5 farm-user, case: OSL46 sends to Septim under `gate.farm.transport: ssh`. Not met: the forward session's command is replaced by the forced command, so the ready line never comes (W2).
- D5 own-user, case: OSL46 serves a Neve hub over `lym peer link`. Met at this level: `hubs`, then one session per hub, then the pairing, then `farmwire`.
- D6 own-user, case: OSL46 server starts under `lym machine start`. Not met: there is no install dir or toolchain parent the operator can create that a subordinate-id runner can read (W3). Today's swap, interop and drive probes also refuse a typical operator machine (W6).
- D7, case: OSL46 keeps Go off; a Neve Go hub lists `[osl46, septim]`. Not met: OSL46 still takes Neve's Go runs, because keep-off acts only on OSL46's own hubs (W5). The per-peer grace also reads listener-wide state (W7).
- D8, case: the Septim farm-user server writes its status record for the operator's `lym farm watch`. Partly met: no step creates a directory the farm user can write and the operator can read (W8).
- D9, case: a deploy on Neve reaches Septim through the Neve link. Met.
- D10: docs review. Met.

**Findings**

W1 — BLOCKING, design, `_lym/discussion/decision-record.md:48` (D1 Bound) and `:128` (D5 Bound). A peer's key under `restrict,port-forwarding,command=...` can log in with `ssh -N -R <port>` and never run its forced command. sshd(8) says `command=` applies only to shell, command or subsystem execution, and that "the client may specify TCP and/or X11 forwarding unless they are explicitly prohibited". So any peer, a revoked one included, holds a remote forward on any loopback port of the farm machine. It can squat the port another peer's sender forward uses. The claim that a revoked peer "reaches only its forced command" is false. Fix: pin each key with `permitlisten` to its own port and state what is left. Evidence: `man 8 sshd`, the `command=` and `permitlisten` entries (OpenSSH 10.2p1).

W2 — BLOCKING, design, `_lym/discussion/decision-record.md:105` and `:111` (D5). Under `gate.farm.transport: ssh` the listener's forward session runs `echo lymfarm-forward-ready; exec cat >/dev/null` (`internal/gatecli/farmssh.go:358`). The listener waits for `ForwardReadyLine` before it treats the forward as held (`internal/farmlisten/forward.go:129`). With D5's forced command `lym farm entry <peer>` on every peer key, sshd ignores that command, so the ready line never arrives. After its capped attempts the listener gives up and drains. This breaks every sender without inbound connections (OSL46 to Septim). D5 does not say that `lym farm entry` serves the forward session, tells it apart through `SSH_ORIGINAL_COMMAND`, or prints the ready line.

W3 — BLOCKING, design, `_lym/discussion/decision-record.md:140-148` (D6 own-user). D6 places only the RAM root. The server keeps pairings and stores "under the install directory", and the runner needs its toolchain. Today those are `lymdirs.FarmInstallDir` `/var/lib/lymfarm` and `lymdirs.FarmToolchainParent` `/var/lib/lymfarm-toolchains` (`internal/lymdirs/dirs.go:503,507`). Root makes both in the setup script (`farmssh.go`, step 4), and the server defaults to that toolchain parent (`internal/farmserve/serve.go:175`, `launch.go:92`). The operator's user cannot create either. A place under the home is hidden by D6's own home mask, and a 0700 home is not readable by a subordinate id. So the claim that "no root step runs" and that a run sees "its own tree, toolchain and stores" fails. Fix: name, through `lymdirs`, the own-user install dir and toolchain parent and how a subordinate-id runner reads the toolchain.

W4 — MEDIUM, design, `_lym/discussion/decision-record.md:70-71` (D3). `gate.farm.ssh` holds an SSH destination. The farm-machine record holds `SSH`, `Key`, `Keys` and `Packages` and no machine name (`internal/gatecli/farmmachine.go:32-41`). D1's live-link check is keyed by machine name. The D1 record's destination comes from the peer's own offer, and Septim cannot know the name Neve reaches it by (port proxy, tailnet, ssh alias; `docs/gate-farm.md:85,194`). D3 does not say how the sender matches `gate.farm.ssh` to a D1 entry, so the carry-over never counts as approved, or it is matched by a string that differs.

W5 — MEDIUM, design, `_lym/discussion/decision-record.md:169-180` (D7). `lym peer keep-off <row>` says the row's gates "never run on this machine", yet only this machine's own placement reads it. A peer's auto chooser sends its Go hub's runs to OSL46 whenever OSL46 accepts the hub under D4, and nothing in D4 or D5 has the server refuse a lease for a kept-off row. The Provision already names the hub's language (`internal/farmlisten/doc.go`, Provisioning). The stated purpose fails for the exact case the entry names: Go is slow on OSL46. Fix: have the server refuse, or report as unavailable, a kept-off row's lease, or narrow the decision's wording.

W6 — MEDIUM, design, `_lym/discussion/decision-record.md:150` (D6 probes). The own-user start probe sits beside today's probes. `ProbeMachine` refuses any swap, interop left on, and any mounted Windows drive (`internal/farmserve/probe.go:95-110,191-208`). An operator's daily machine (a Linux desktop with swap, or a WSL distribution with automount and interop on) fails these and serves no peer in own-user mode. D6 does not state that own-user mode requires no swap, interop off and no drive mounts on the operator's own distribution. It also does not say whether any of those probes changes for own-user mode, for example by masking drive mounts in the runner's namespace.

W7 — LOW, consistency, `_lym/discussion/decision-record.md:171` (D7). D7 has a kept-off run wait "for a listed peer the listener still expects within its first-dial or redial grace". `AwaitsFirstDial` and `Redialing` are true only while the listener holds no farm at all (`len(s.Farms) == 0`, `internal/farmlisten/state.go:172,184`), and the listener keeps one `Lost`. Once one peer is connected, no other listed peer counts as expected, so the per-peer grace the decision cites does not exist. Line 170 also ends with a comma before the sentence "Such a run…".

W8 — LOW, design, `_lym/discussion/decision-record.md:185` (D8). On a farm-user machine the server, running as the farm user, writes the status record outside the install dir and the RAM root, where the operator can read it. D5 lists what the peer setup script makes (the policy directory and the `lym` install), and that list has no directory the farm user may write there.

Tool calls (3; none created throwaway repositories):
1. grep of `farmlisten/forward.go`, `gatecli/farmmachine.go` and `docs/gate-farm.md`: the forward session's command, the farm-machine record's fields and Septim's layout were not in my context.
2. `farmlisten/forward.go` lines 40–75 plus grep for `ForwardReadyLine`: to confirm the command the forward session runs on the farm.
3. This report needed no further call.
