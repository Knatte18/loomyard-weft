---
round: 1
focus:
  - "internal/creelengine/journal.go writeLine and its callers: after a failed write or sync, are file, pool and writer state consistent on every append path? Settle it for an append that writes more than one line, for the first write to a new day file (high-water record), and for the case where the Truncate itself fails and the writer keeps appending."
  - "internal/creelengine/receive.go Deliver reply guard: do outbound.To and HubMail.Sender hold the same address form for every way a message can be posted and a reply sent, including after a journal fold, so that no legitimate reply is refused?"
  - "internal/creelengine/machineinbound.go DeliverMachine dedupe: is every compared field (DeliveredTo, ReplyTo, Body, RemotePosted) unchanged on the held message across restart, journal fold and any later event, so a true retry is still answered accepted? Compare with the cross-hub comparison in receive.go."
  - "internal/creelengine/machineinbound.go clash refusal: what does the machine relay do with this error, and does the error text's stated way forward match what the sender and the retention code really do?"
  - "Tests in crosshub_test.go, verbs_test.go, machinemail_test.go and the writeFault seam in export_test.go: does each changed behaviour have a case that would fail without it, including each compared field of the clash check and a sync failure as distinct from a short write?"
  - "Comments and docs the change touches or leaves behind (doc.go, the Deliver, DeliverMachine and writeLine comments): does each still describe what the code does, and does the repository's comment convention hold?"
---

Seed focus for round 1, drawn from the decision record's three bugs and the three commits in `6eadb4a3e..HEAD`.
