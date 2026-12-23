```yaml
lens: walkthrough
outcome: reported
```

Task: walk each decision's mechanism end to end with one concrete case, as the walkthrough lens.

**Findings**

1. **BLOCKING, D4: two WSL distributions never learn each other.**
   - Case: Septim and a second WSL machine W, both with a feed.
     1. W dials Septim through the port proxy.
     2. Septim serves a proxied connection only when it proves a key Septim "already learned by dialling". It has none for W, so it refuses.
     3. Septim's dial to W meets the same refusal.
   - Neither side ever hands the other its key, so D4's rationale ("lets two WSL distributions find each other, since each dials the other") fails.
   - Fix: a proxied, unproven connection is answered with this machine's own name and key, and nothing about the caller is recorded or granted. The dialler then learns from the address it dialled.

2. **MEDIUM, D11 with D1 and D3: the join must find peers before the yes that lets it be found.**
   - Case: C runs its first `lym peer join`.
     1. D11 has the join run a discovery round and show the machines and the release key before the yes.
     2. D1 says the machine is not found until it joins.
     3. D3 has A and B learn and link C on any exchange with it.
   - A "no" on C would therefore leave C recorded on A and B.
   - Fix: say the round only asks peers for their name and release key and marks the caller as not joined, so peers record nothing.

3. **MEDIUM, D4 with D11 and D1: a fresh WSL farm needs more than one opt-in.**
   - Case: a new Windows machine with no farm user runs `lym peer join --farm-for all`.
     1. The feed comes from the Windows script, which has not run, so the discovery round finds nothing.
     2. No release key is pinned, and D11 pins one only in a later join.
     3. D4 meanwhile tells a machine with no feed to use `--ssh`.
   - Fix: on such a machine the join first writes the Windows script and stops there, recording no role, and the operator joins once the script has run. State this as the WSL order.

4. **MEDIUM, D15: a pair linked today with no tailnet is cut off by the upgrade.**
   - Case: a sender with `gate.farm.transport` set to `ssh` and a farm-user farm, paired by token.
     1. The peer-service link is tailnet only today, so this pair has none.
     2. Its releases travel over the farm connection and the caller's SSH deploy, and D6 and D7 remove both.
     3. The upgraded sender has no way to reach the old farm, and D15's "a link … carries releases alone" does not apply.
   - This contradicts "must neither cut a farm off for good".
   - Fix: say such a pair needs lym installed by hand on the farm and one `lym peer join --ssh`, and have `lym peer list` name it.

5. **MEDIUM, D1 and D10: `--trust-orch` and `--farm-for` take a name before any key is bound to it.**
   - Case: the operator runs `lym peer join --farm-for neve --trust-orch neve` while Neve is offline.
     1. D3 binds a name to the first node that presents it.
     2. Another node of the tailnet user that calls itself `neve` first gets the farm use and the trusted orch mail.
   - This also breaks the Open risks claim that such a machine cannot instruct an agent.
   - Fix: `--trust-orch` takes only a machine already linked, or found and shown in the same join, and binds to its key.

6. **LOW, D3 and D8: `lym peer block <machine> --remove` does two jobs.**
   - Case: a reinstalled laptop, a new tailnet node, comes back under its old name.
   - D3's way forward is `block --remove`, but the machine was never blocked, and D8 defines `--remove` only as lifting a block.
   - Fix: say that `--remove` also drops the recorded key and node id, or name a separate verb.

7. **LOW, D8: ending the link must not end the run it promises to let finish.**
   - Case: Septim blocks C while C's run is on it.
   - Under D6 the run's connection passes through the same peer service, and D8 says only that the block "ends the link".
   - Fix: say that open farm connections stay until their granted runs end.

8. **LOW, D7: two release routes reach the farm user's server.**
   - Case: Septim's peer service installs a release.
     1. Today's share directory makes the farm server swap by itself.
     2. D7 also has the peer service bring the release with a check and a swap back.
   - The record does not say which route stays, and the server could swap before the check starts.
   - `release-install` also checks the key baked into the root-owned login. A key pinned after the peer setup script ran is refused there until the script runs again.

9. **LOW, D13: the way forward is wrong for a farm-user machine.**
   - Case: native Linux in farm-user mode with swap on.
   - D7 starts that server through a loopback login, not a user unit, so "start through the unit with `lym peer join`" cannot help. Turning swap off is its only way.

**Cases walked**

| Decision | Case | Purpose met |
| --- | --- | --- |
| D1 | C joins with a role, then leaves | yes, bar finding 2 |
| D2 | Neve sends to Septim; OSL46 asks Neve | yes |
| D3 | C on native Linux meets Neve; key change from the same node | yes, bar finding 6 |
| D4 | Septim meets Neve | yes: Septim dials, and Neve sees the host's listed address |
| D4 | Septim meets another WSL machine | no, finding 1 |
| D5 | OSL46 joins with `--ssh` to Septim's operator user | yes |
| D5 | only the group member can log in | yes, with one extra command there, as stated |
| D6 | OSL46 to Septim and back over OSL46's login | yes |
| D7 | Septim takes a release and restarts its server | partly, finding 8 |
| D8 | C blocked, returns renamed on the same node | yes, bar finding 7 |
| D9 | two senders share Septim's pool | yes |
| D10 | an unnamed machine's orch posts mail | yes for a linked name; no for an unlinked one, finding 5 |
| D11 | C pins the key A and B name | yes on native Linux, bar finding 2; no on fresh WSL, finding 3 |
| D12 | a hub with `gate.farm.enabled` true and `gate.farm.peers` set | yes |
| D13 | laptop with a swap file, own-user unit | yes |
| D13 | farm-user machine with swap on | no, finding 9 |
| D14 | `lym peer start` as the Windows script's last step | yes after a join |
| D15 | Neve upgraded, Septim old, on the tailnet | yes: the release goes over today's link, then the recorded key serves the proxied dial without a feed |
| D15 | a pair with no tailnet | no, finding 4 |
| D16 | the lines read against the decisions | yes |

Further tool calls: none.
