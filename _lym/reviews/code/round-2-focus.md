---
round: 2
focus:
  - "internal/battencli/cancelcmd.go (cancelAside, cancelVerdict) with internal/battencli/cancel.go: does a cancel of a parked run, and the discard, get past the real run verdict and reach the park-mark clear, does every verb a parked way forward names act on a parked run, and does a test drive the real verdict rather than an injected one?"
  - "internal/pairteardown/parkmark.go (ClearParkMark) as called by the goto in internal/loomcli: for each state of the working and committed plan-ahead record (mark held or not, working record absent, undecodable, cleared but uncommitted, merged tip unsettled), and after a failed commit and retry, what is written and committed, and does it match the decision record?"
  - "internal/loomcli/aheadwiring.go (parkedGotoAdmission) and internal/loomcli/aheadawait_integration_test.go: are the driver lock and batten's run lock each enforced and each pinned by a test, and what can start between the probe and the written move?"
  - "internal/battenshed InnerRun respawn cap under ResumeParked, with the wiring in internal/battencli/wire.go and startCmd: is the count reset only once per process, and do tests fail if the flag stops reaching the InnerRun deps or the verdict's aside?"
  - "internal/pairteardown/runread.go (ReadRun park-mark read): how do a decode error or a read error on the committed plan-ahead record affect the cancel and the dobby view?"
---

Each entry names a place and a question; severity and verdict are the reviewer's to set.
