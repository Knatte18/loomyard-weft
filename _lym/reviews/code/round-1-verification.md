---
round: 1
entries:
  - key: inject-forward-skip-tented-receiver-check
    status: closed
    finding: F1
    reason: "8fa395306 adds s.refuseTentedReceiver(sender, receiver) to Forward before readStrands and to inject after checkMayAct; 8d1263cad narrows the self-exemption to a strand's own command inject (sender.Name != target.Name || command.Name == \"\"), and TestStore_TentedSenderMail gains inject, forward and remote-control rows expecting the relaunch refusal and nothing journaled"
---
