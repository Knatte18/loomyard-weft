---
round: 2
entries:
  - key: shared-farm-user-no-peer-identity
    status: closed
    finding: F1
    reason: "decision-record.md D5 lines 114-122 and D1 lines 30,49-50 now pin a loopback port per accepted hub, authorize each peer key with restrict, the forced command, port-forwarding and permitlisten for its own ports only, give the peer setup script the whole sshd drop-in, and rewrite both Bounds with the sshd(8) citation."
  - key: d3-carryover-breaks-both-sides-approval
    status: closed
    finding: F2
    reason: "decision-record.md D3 lines 72-80 resolves gate.farm.ssh to the D1 entry by user, host and port with a way-forward cause, and D4 lines 98-101 makes a missing policy file approve no peer, serves no unapproved pairing and drops earlier-build pairings at every start; the acceptance criterion at lines 291-295 matches."
  - key: forced-command-replaces-sender-sessions
    status: closed
    finding: F3
    reason: "decision-record.md D5 lines 123-134 names the command words forward, port, start and packages read from SSH_ORIGINAL_COMMAND, refuses any other with a way forward, and moves the sender's start, forward and probe paths to them; the criterion at lines 299-301 covers the entry over the direct transport, a stated difference from the SSH-transport run since farmkit holds no sshd."
  - key: own-user-no-install-toolchain-status-dirs
    status: closed
    finding: F4
    reason: "decision-record.md D6 lines 171-177 places the own-user install directory and toolchain parent under the user state dir, bind-mounted under the /srv tmpfs with restart survival stated, and D8 lines 223-225 names each mode's status directory, owner and mode, with the farm-user one made by the peer setup script (line 119)."
  - key: keep-off-does-not-bind-peer-runs
    status: closed
    finding: F5
    reason: "decision-record.md D7 lines 201-205 makes the server refuse leases for a kept-off row read from the pairing's gate.scoper row and report a refusal cause, and the D7 acceptance criterion at lines 304-307 adds the row that a kept-off row keeps a peer's run off the server."
---
