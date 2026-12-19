---
round: 1
entries:
  - key: reapprove-path-misread-as-fault
    status: closed
    finding: F1
    reason: "2e51be370 and 5690e3789 drop the pairing-prompt fault and tailnet-discovery claim, fix the count, preamble and index, and give the re-approve reading matching verbs.go runApprove and gate-farm.md; the dropped pool_slots comparison supported nothing, since both paths default to 1 slot"
  - key: step1-records-unstated-gaps
    status: closed
    finding: F2
    reason: "2e51be370 adds a list under step 1 stating Septim's and Neve's root steps, repeated starts, the own-user probe and the uname and lym machine outputs as recorded, not run or not captured"
  - key: step2-records-unstated-gaps
    status: closed
    finding: F3
    reason: "2e51be370 states in step 2 that Septim's join output, the offer call and the rest of the offer, and Septim's peer list entry beyond the name were not captured"
---
