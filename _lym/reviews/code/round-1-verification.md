---
round: 1
entries:
  - key: dropped-message-rehandled-next-read
    status: closed
    finding: F1
    reason: "Commit 74a6e2ac0 adds relayRecord.Dropped (relay.go), dropFailedMessage appends message.ID through updateRecord before the hub event and returns that write's error, readMailbox skips ids in record.Dropped and prunes Dropped by handled on the acknowledged read; doc comments and doc.go updated, and module_test.go drives an unacknowledged read via failAcks asserting the dropped question is never forwarded."
---
