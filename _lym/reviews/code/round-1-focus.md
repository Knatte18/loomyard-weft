---
round: 1
focus:
  - "internal/creelcli/smoke_broker_test.go, approvalEntryPath and brokerApprovalStoreBeneathHome: does the path they compute match where the tenter version this module depends on writes the approval (store location, key derivation, link resolution, entry kind)? Read tenter's source rather than the diff's comments."
  - "approveTenter's cleanup: os.RemoveAll also succeeds on a path that does not exist, so does anything in the test show that the removed path is the entry the approval wrote, and would a drift in tenter's naming be noticed?"
  - "Does one run of the broker test leave anything else in the account's tenter state besides the entry the cleanup removes (other approved config directories, lock or temporary files, created parent directories)?"
  - "approveTenter's cleanup registration: given Cleanup's last-in-first-out order and the hub's own teardown, can a process that still needs the approval be running when the entry is removed, and on which exit paths (Skip, Fatalf, a failed approval) does the removal run or not run?"
  - "The decision record asks for a test seam first and removal only failing that: do the pinned tenter's exported API and environment handling bear out the claim in the commit message and the new comment that no seam can redirect the store?"
---

Seed focus for round 1. The diff is one commit touching one test file, and it takes the record's fallback
(remove the entry) over its preferred option (a seam for the store). The questions above concern whether the
removal reaches what the test writes and whether the stated reason for the fallback holds.
