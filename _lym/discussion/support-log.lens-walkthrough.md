```yaml
lens: walkthrough
outcome: reported
```

Task: walk each decision's mechanism end to end with one concrete case, and check that the end state meets the decision's purpose.

**Findings**

1. **BLOCKING, D12 (and D16, which rides on it): discovery cannot run inside a WSL2 farm, the main farm case (Septim).**
   - Case: Septim serves as a farm user under WSL2, NAT networking, interop off, and Tailscale on the Windows host.
   - Step 1: the peer service in the distribution reads `tailscale status --json`. The distribution has no `tailscale`, and with interop off it cannot run `tailscale.exe`. It finds no tailnet addresses, so it binds nothing and dials no one.
   - Step 2: Neve dials Septim's Windows tailnet address on the discovery port. The Windows script forwards only the SSH port to WSL's NAT address, so nothing answers.
   - End state: the two machines never meet, and the release channel of D16 never forms.
   - Evidence: `docs/gate-farm.md` "Reaching the farm away from home" says to join the farm's *Windows host* to the tailnet. It also says the script points only the SSH port at the distribution. `networkingMode=nat` and `[interop] enabled=false` are required settings.
   - The record needs to say how a WSL farm finds its tailnet identity, for example from a forwarded port and an address the hub supplies, or from one-sided discovery from the hub. It also needs the Windows script to forward the discovery port.

2. **BLOCKING, D8 with D9: switching sshd to the keys command can lock the farm user out for good.**
   - Case: Septim's farm user still runs an older `lym` with no keys mode, and the operator runs the new root step.
   - Step 1: the drop-in now names the wrapper, and `authorized_keys` is emptied.
   - Step 2: a hub logs in. The wrapper runs the farm user's old `lym`, which has no keys mode, so it prints nothing and the login is refused.
   - Step 3: a newer `lym` reaches the farm user only through a caller's push over a link, and that link needs a login. With per-approval script runs gone, nothing else installs it.
   - End state: no peer can log in, and the record names no way out.
   - The record must say that the root step installs or checks the farm user's `lym` before it writes the drop-in. Today the peer setup script does that install; the D9 record drops it silently.

3. **BLOCKING, D10: after a Windows reboot the farm is unreachable, because the port proxy points at a stale address.**
   - Case: Septim reboots and the operator signs in.
   - Step 1: the logon task runs the distribution's root step and opens the `lymfarm SSH` window.
   - Step 2: the WSL2 VM gets a new NAT address at this boot. The port proxy and firewall rule still point at the old address, and the task does not refresh them.
   - End state: sshd runs, but no hub reaches it.
   - Evidence: `docs/gate-farm.md` says the script "points the port … at WSL's current NAT address". It also says to run the script "again after a reboot", which is the step D10 is meant to remove.
   - The logon task must repoint the proxy, an administrator step, so the task must run with highest privileges, and the record should say so.

4. **MEDIUM, D12 and D13: the hubs and packages an offer carries are undefined and go stale.**
   - Case: the peer service on Neve starts and exchanges offers with Septim.
   - D3 gives the service its facts "as plain data at start". `gate.farm.packages` and `gate.farm.enabled` live in each hub's config, and a hub's config changes while the service runs: a new hub, the farm turned on.
   - D12 does not say which hubs count as hubs "each side would send": every hub with the farm on, or only those whose `gate.farm.peers` names the peer, which a hub cannot name before discovery.
   - End state: the approval prompt of D13 can show the wrong set of hubs and packages, the very thing the yes is meant to make visible.
   - The record should define the hub criterion and say how the service rereads it.

5. **MEDIUM, D14: the pool is fixed when the farm-user server starts, but the sum of caps changes.**
   - Case: a new peer is approved while the server is running.
   - D14 says the pool is read from the policy at every lease. Today the farm-user server takes its pool size when it starts and drains or joins by comparing counts. The record removes that comparison but does not say the scheduler's pool resizes live.
   - A pool sized at start keeps the old sum, so the new peer's approved slots are not served. The record should say that the pool resizes at each lease.

6. **LOW, D11: "makes the peer keys" at start has no peer to make them for.**
   - Keys are per peer (support log, turn 2; `docs/gate-farm.md` "Each machine has a key of its own for each peer"), and D12 makes them on first contact.
   - Also, "runs the start probes" on a farm-user machine runs, as the operator, probes that belong to the farm user's server. The record does not say which user runs them.

7. **LOW, D9: two channels carry a hub's packages.**
   - D9 has the listener send `gate.farm.packages` over the link, and also has packages accepted in the approval of D13.
   - A package that arrives over the link after approval is never installed (D9's bound), so the link channel has no effect. Drop one channel or state its role.

**Decisions walked**
- D1: the module at `github.com/Knatte18/lymnet` built through a `replace` from the root. Met.
- D2: `gatecli` placement imports `farmcore` from the module, and the network layer has no farm import. Met.
- D3: `lym farm serve` builds the job implementation on `gaterun` and hands it in. Met.
- D4: a module record rewrite goes through the module's own record owner. Met.
- D5: a runner test re-executes its test binary with a helper-role variable. Met.
- D6: the container sshd with the keys command at a root-owned path, which the writer's experiment confirmed. Met.
- D7: `lym gate test ./lymnet/x` and a farm run of the two-module tree. Met.
- D8: a hub login after the switch on a farm with an old `lym`. **Not met** (finding 2).
- D9: the Windows script read at `\\wsl.localhost` and run by an administrator. Met, but see finding 7.
- D10: a Windows reboot. **Not met** (finding 3). A Linux own-user machine with a user unit and lingering: met.
- D11: a second run of `lym peer start` changes nothing. Met, with finding 6.
- D12: Neve and Septim on a WSL farm. **Not met** (finding 1). Two native Linux machines: met.
- D13: the approval prompt's hub list. Partly met (finding 4). The pairing code derived from both offers: met.
- D14: a new approval while the server runs. Partly met (finding 5).
- D15: `lym peer join` names what each side lacks. Met.
- D16: a serve-only WSL machine's own `lym`. **Not met** (finding 1).
- D17: the manual `--offer` path. Met.
- D18: the docs and glossary lines. Met.

**Further tool calls:** none.
