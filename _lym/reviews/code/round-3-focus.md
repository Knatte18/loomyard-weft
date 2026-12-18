---
round: 3
focus:
  - "internal/creelengine/machineinbound.go DeliverMachine: when the peer program and the relay's reader each deliver the same machine message, with the same sender address, sending id, receiver, reply-to and body but different post times (the link passes the sending creel's post time, the relay's reader passes the Slack message timestamp), is the message stored once and the second copy answered with the held id, or refused as an id clash? Check the doc comments and the creelengine package doc against what the code does."
  - "internal/creelengine/machinemail_test.go TestStore_MachineInbound: does the row for a message both carriers bring deliver the two copies with different post times, so that it would fail if the post-time comparison were restored? Check that no other row of the test, changed for this, loosens what it pins."
  - "pattern/PATTERN-network-module.md and PATTERN.md, the network-module entry: do the Rule line and the PATTERN.md line say the module is reached through its API and its interfaces, given that farmjob.Jobs, peerservice.HubFacts and peerservice.MachineMail all cross into the module?"
---
Round 3 checks the fixes for the two BLOCKING findings of round 2: the dedupe on post time, and the network-module rule wording.
