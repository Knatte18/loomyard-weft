---
verdict: BLOCKING
findings:
  - id: F7
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:116
    summary: "D5 authorizes each peer key with permitlisten=\"localhost:<port>\", but sshd treats the listen host localhost differently from an explicit 127.0.0.1, and the sender's forward command today requests 127.0.0.1, so every pinned-port forward would be refused."
    fix: "In D5 (decision-record.md:116, the sentence that ends 'so a remote forward binds those ports and no other') state that the sender's reverse forward names no listen host, in the form -R <port>:<listener host>:<listener port>, so ssh sends the host name localhost and sshd matches it against permitlisten=\"localhost:<port>\"; state that the forward command in `internal/gatecli/farmssh.go`, which today builds its -R argument as 127.0.0.1:<port>:<host>:<port>, changes to that form. Add the pin to D5's Bound beside the existing sshd(8) citation: the sshd(8) permitlisten entry, read in OpenSSH_10.2p1, says ssh sends the host name localhost when no listen host was given and that this name is treated differently from the explicit addresses 127.0.0.1 and ::1. Unverified: that sshd under GatewayPorts no binds the loopback for a localhost request and the server's dial of 127.0.0.1:<port> reaches it; I ran no sshd, and that is the man page's statement of GatewayPorts, so the fixer should cite sshd_config(5) for it."
  - id: F8
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:98
    summary: "On a farm-user machine the farm user cannot read the D1 record, which D4 itself replaces by a separate policy file, yet the policy file is defined to hold only D4's hub list, caps and serving switch; D5's port command, the pinned ports the server dials, and D7's kept-off rows are D1-record facts that the farm user's entry and server have no stated way to read."
    fix: "In D4 (decision-record.md:98-103) state what the policy file holds per peer and per machine: for each peer its approval, each accepted hub origin with the loopback port the D1 record pins for that hub, and the slot cap; for the machine the serving switch and the kept-off language rows. State that every `lym peer` verb that changes any of those rewrites the file in the same step, and that on a farm-user machine `lym farm entry` and the server read only that file, never the D1 record, since the D1 record lies under the operator's user state dir. Then change D5's `port <origin>` clause (decision-record.md:125) and D7's refusal of a kept-off row (decision-record.md:202) to name the policy file as the source on a farm-user machine, the D1 record on an own-user machine. Unverified: the farm user's lack of read right on the operator's state dir; I read `internal/standalonestate/standalonestate.go`, whose UserStateDir lies under the invoking user's home, and the record's own D4 text, which makes a separate directory the farm user can read for that reason."
prior:
  - id: F1
    status: resolved
    answer: "D5 now authorizes the peer key with restrict, port-forwarding and one permitlisten per pinned port, the peer setup script alone writes the sshd settings and the sender's script writes none, and D1's and D5's Bounds state the pinned-port limit. The host-name defect in the permitlisten value is F7."
  - id: F2
    status: resolved
    answer: "D3 matches gate.farm.ssh to the D1 entry by user, host and port and names gate.farm.peers as the way forward on none or several; D4 drops an earlier build's pairing at every start and approves no peer without a readable policy file."
  - id: F3
    status: resolved
    answer: "D5 lists the command words forward, port, start and packages, refuses any other with the words as the way forward, and the acceptance criterion drives start, packages and forward through the entry."
  - id: F4
    status: resolved
    answer: "D6 places the own-user install directory and toolchain parent under the user state dir and bind-mounts them under the server's /srv tmpfs; D8 names the status directory per mode with owner and mode."
  - id: F5
    status: resolved
    answer: "D7 has the server refuse a kept-off row's leases, read from the row the pairing carries, and refuse a pairing with no row while any row is kept off; the criterion has the row. The policy-file source of the kept-off rows on a farm-user machine is F8."
  - id: F6
    status: resolved
    answer: "D4 reports a refusal cause apart from the slot count and Hold, and D7 counts a peer that reported one longer than RedialGrace as unable to take the run; both names exist in internal/farmlisten/state.go and internal/farmwire/runmessages.go."
---

### [BLOCKING] D5's permitlisten host does not match the forward the sender sends

**Location:** `_lym/discussion/decision-record.md:116`
**Issue:** D5 writes one `permitlisten="localhost:<port>"` per pinned port.
The sshd(8) page of OpenSSH_10.2p1 on this machine says `ssh` sends the host name `localhost` when no listen host is given, and that this name is treated differently from the explicit addresses `127.0.0.1` and `::1`.
The sender's forward command in `internal/gatecli/farmssh.go:354-358` requests `127.0.0.1:<port>:<host>:<port>`.
Read as written, the record has the sender forward "that port" with no word on the listen host, so a plan that reuses today's command has sshd refuse each forward.
The Bound that the forward binds "its own pinned loopback ports and no other" then holds, but the transport under `gate.farm.transport: ssh` is down for every peer.
The record rests on a tool fact and states neither the observed matching nor where it is pinned.

### [BLOCKING] The policy file does not hold the facts the farm user's entry and server read

**Location:** `_lym/discussion/decision-record.md:98`
**Issue:** D4 gives a farm-user machine a policy file apart from the D1 record because the farm user reads the former, and its text lists the hub list, slot caps and serving switch as the file's facts.
D5's `lym farm entry port <origin>` prints "the loopback port the D1 record pins", the server dials that pinned port, and D7's keep-off is recorded "in the D1 record" and refused by the server.
All three run as the farm user, which has no stated way to read the D1 record.
A plan writer reading only the record cannot tell where the farm-user side gets a port, or a kept-off row, so keep-off and the `port` command have no source on the machine the design is built around.

## Rejected

- Focus 1, forward on another loopback port: with `restrict`, `port-forwarding` and `permitlisten` per pinned port, a login opens a remote forward only on its own pinned ports, as D1 and D5's Bounds now say; not a defect beyond F7.
- Focus 1, colliding ports: pins are distinct across every peer and shared only by one sender's hubs of one origin, which D5 states with the down cause; not a defect.
- Focus 1, two scripts writing sshd settings: D5 and the plan notes give the peer setup script alone the sshd drop-in and `authorized_keys`; not a defect.
- Focus 2, resolving `gate.farm.ssh` to a D1 entry and a new server's earlier pairings and missing policy file: D3 and D4 now settle each; not a defect.
- Focus 3, session kinds under the forced command: D5 names `forward`, `port`, `start` and `packages`, the way it tells them apart and its refusal; the criterion exercises them over the direct transport and rests the sshd behavior on the citation; not a defect.
- Focus 4, own-user directories: D6 and D8 name them under the user state dir, bind-mounted under `/srv`, and give the farm-user status directory its owner and mode; not a defect.
- Focus 5, keep-off with a kept-off row, and a kept-off run against peers that all report a refusal cause: D7 refuses the leases and fails with the way forward once every connected listed peer has reported a cause past `RedialGrace`; not a defect beyond F8.
