```yaml
lens: fix-consistency
outcome: reported
```

Task: check, through the fix-consistency lens, that the round-2 change set agrees with the text around it and that no change left its twin stale.

**1. MEDIUM.** D5's sshd step and the sender's farm setup script, which still writes the same port.
- **Changed text:** "It writes the whole sshd drop-in of today's farm setup, its port, root login, gateway ports and keepalive settings" and "A sender's farm setup script keeps its other steps".
- **Summary:** the peer setup script now sets sshd's port, but nothing names where it gets the port from. The sender's script keeps its Windows steps, which use the same port, so two scripts written on two machines must agree on it and no source is named for it.
- **Evidence:** `renderFarmSetupScript(port, …)` fills `{port}` from the sender's side, in internal/gatecli/farmssh.go. Steps 6 and 7 (the keeper window and the `netsh interface portproxy add v4tov4 listenport={port}`) stay in the sender's script. The D1 record (decision-record D1, "For each peer the record holds…") holds no sshd port for this machine.

**2. MEDIUM.** D3's carry-over lookup, which depends on D2's offer.
- **Changed text:** "the sender takes the D1 entry whose SSH destination equals `gate.farm.ssh`".
- **Summary:** D2 still says the offer carries only "its SSH destination when it takes inbound connections". It does not say this is the farm user's destination. `gate.farm.ssh` names the farm user (D3: "the hub's farm machine reached as the farm user"). If Septim's offer names the operator's login, the equality never holds and every carry-over falls to the `gate.farm.peers` way forward.
- **Evidence:** D2's first line, unchanged; D1's record line, "its SSH destination when it takes inbound connections"; D5, "the sender logs in over SSH as the farm user".

**3. LOW.** D3, where the changed lookup sits beside text it left as it was.
- **Changed text:** "when no entry or several match, the gate's farm down cause says so and names setting `gate.farm.peers` as the way forward".
- **Summary:** two problems.
  - D3's next lines still call the carry-over's way forward "a one-time step per pair of machines that changes no config", but the new no-match path is a config change.
  - D3 does not say what happens to an unmatched `gate.farm.ssh` once `gate.farm.peers` names the machine. Is it skipped, or does it keep refusing? The refusal's way forward may lead back to the same refusal.
- **Evidence:** D3, "Until then a hub paired with Septim today runs on its own machine … a one-time step per pair of machines that changes no config."

**4. LOW.** The constraints line, which no longer lists every `lymdirs` path.
- **Changed text:** D1's port "taken from a range `lymdirs` names"; D6's install directory and toolchain parent "in directories `lymdirs` names under the user state dir" with bind-mount paths "`lymdirs` names under the `/srv` tmpfs"; D8's directory "`lymdirs` names for each mode".
- **Summary:** the `PATTERN-lym-files` line still lists only the D1 record, D4's policy file and D8's status record as named by `lymdirs`. It omits the new port range, the own-user directories and their mount points, and D8's per-mode directories.
- **Evidence:** the Constraints bullet "`PATTERN-lym-files`: the D1 record, D4's policy file and D8's status record are named by `lymdirs`".

**5. LOW.** The auto-mode assumption on farm-user logins.
- **Changed text:** D5's Bound, which now says a login may also hold "a remote forward on its own pinned loopback ports and no other".
- **Summary:** the auto-mode assumption still reads "each peer's login held to a forced command naming it", and D6 still says "No peer runs anything as that user but its forced command". Neither mentions the pinned forward that the Bounds now grant.
- **Evidence:** the first Auto-mode assumptions bullet; D6, its second line.

No further tool calls; my context already held everything this lens needed. I created no throwaway repositories.
