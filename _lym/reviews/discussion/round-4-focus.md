---
round: 4
focus:
  - "In decision-record.md D5 (the sentence authorizing each peer key with permitlisten per pinned port), settle whether the record names the listen host the sender's reverse forward requests and the host name sshd matches against permitlisten, and whether the record pins that matching with the sshd(8) or sshd_config(5) text. The sender's forward command in internal/gatecli/farmssh.go builds its -R argument as 127.0.0.1:<port>:<host>:<port>; check that the record's forward form and its permitlisten value agree with each other."
  - "In decision-record.md D4 (policy file), D5 (`lym farm entry port <origin>`, the server's dial of the pinned port) and D7 (refusal of a kept-off row), settle for every fact the farm user's entry and server read, namely the pinned loopback port per hub origin, the per-peer approval, the slot cap, the serving switch and the kept-off rows, whether the record names a source the farm user can read on a farm-user machine, given that the D1 record lies under the operator's user state dir. Check that each `lym peer` verb that changes such a fact is stated to update that source."
  - "Check that any text added to D4, D5 or D7 for the two questions above keeps the Bounds of D1 and D5 true (a login opens a remote forward only on its own pinned ports) and adds no unbounded verb, flag or guard downgrade."
---

Round 4 reviews the changes made for the two BLOCKING findings of round 3 and the Bounds they touch. The settled remainder needs no re-review.
