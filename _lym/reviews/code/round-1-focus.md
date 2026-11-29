---
round: 1
focus:
  - "internal/loomcli/smoke_recordseedresume_test.go and waitForCurrentProducer: for each case, does the post-resume assertion show Discussion-Write running as a result of the recovery verbs, or could it pass on status written before the resume, by goto or start, or with no live driver?"
  - "Both cases against the amended board entry: does each follow the entry's goto, start where needed and resume sequence, and how does the entry's batten-pair case of the Stuck reason relate to what the diff covers and what _lym/landing/summary.md says it leaves out?"
  - "holdDiscussionWriteRunning: do the local shuttle and shed layers take effect for the driver the verbs spawn, do the timing claims in its comment, the file header and the change description match the code, and is the use of the providerless config borne out?"
  - "Timing and isolation of the parallel subtests: is there a race between the driver a verb spawns and the next verb or the status read, are the waits bounded soundly, and does teardown leave no driver, tmux server or later halt activity behind?"
  - "The new test file's build constraint and tier gate: does it run in the tier the answer key asks for, consistent with the repository's rules for tmux-using tests and with the helpers moved into internal/loomcli/smoke_helpers_test.go?"
  - "The helper move out of internal/loomcli/jacquardrecord_integration_test.go: is behaviour unchanged, do both build tags still see every symbol, and do file headers and doc comments in both files still describe their contents?"
---

Seed focus for round 1.
The answer key is a decision record alone, and the range is test code only, so the weight falls on whether the new test can fail for the behaviour its name states.
