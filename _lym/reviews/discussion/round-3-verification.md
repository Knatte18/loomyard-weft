---
round: 3
entries:
  - key: permitlisten-host-mismatch-sender-forward
    status: closed
    finding: F7
    reason: "decision-record.md D5 (lines 121-124) now says the sender's -R names no listen host so ssh sends localhost and matches permitlisten=\"localhost:<port>\", names the farmssh.go change, and the Bound (lines 163-165) cites sshd(8) permitlisten and sshd_config(5) GatewayPorts."
  - key: policy-file-lacks-port-and-kept-off-facts
    status: closed
    finding: F8
    reason: "decision-record.md D4 (lines 104-109) now lists per-peer approval, origins with pinned ports, slot cap, serving switch and kept-off rows, says verbs rewrite the file, and says entry and server read only it on a farm-user machine; D5 port clause (line 133) and D7 (lines 211-213) name the policy file as the source."
---
