---
round: 3
focus:
  - "Line counts of internal/gatecli/doc.go and internal/gateslot/runlog.go against their entries in cmd/lym/filelength_test.go: does each file stay at or under its ratchet entry, and is each entry no higher than the file at the review base?"
  - "_lym/landing/summary.md against the diff: does it name the tier-timeout unit change from 500ms to 3s in TestGateTest_TimeoutsOrphansAndSignalsLeaveNoProcessOrSlot with its measured cause, and does its Tests section describe only rows that exist in the placement tests?"
---

The first entry checks the file-length edits made to clear two ratchet overruns.
The second checks the change description after the same edits.
