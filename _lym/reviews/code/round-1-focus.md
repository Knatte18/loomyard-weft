---
round: 1
focus:
  - "Own-branch removal after a checkout (internal/fabriccore/removal.go, internal/fabricengine/remove.go): does every branch the pair made (slug code and records, local and origin) get removed whatever is checked out, including detached HEAD, a missing own branch, and a checkout on a branch that is no other slug's? Can any path delete a code branch the pair did not make?"
  - "Loss safety of the own branches (removal.go, remove.go, remoteteardown.go): is the records tip archived before its local and origin deletion, including when the archive is skipped as already taken or fails? Is origin deletion of the own code branch gated against unlanded or unpushed work as the local deletion is, also when the local branch is kept or absent?"
  - "Follow-up remote job (teardownjob.go TeardownJob.Then, remoteteardown.go, replay.go): does it run only under the stated conditions, survive replay and handoff, report its failures, and stay compatible with a binary that reads the job record without the new field? Weigh that against the Merge danger door and blast radius in the change description."
  - "Parent reset guard (internal/fabriccore/handover.go, landingreads.go, fabricengine/handover.go): does it keep every other run's unpushed commit in all reset paths, including landings off the first-parent line or without the trailer, and is read failure handled safely? Check the change description's claim that the run pusher's other reset path may be left as is against the amended entry, and check the Root-Cause trailer against the code."
  - "RepoHandles (snapshotread.go, snapshotorigin.go, pairteardown/runread.go, parkmark.go): can a shared handle return stale refs or objects after a fetch or external write within one listing, is concurrent use of a handle safe, and are all the fabric reads the entry names served by the one handle set?"
  - "Run listing measurement: do the change description's figures satisfy the added decision and the entry's request for CPU-seconds and git process count before and after, and is each claim borne out by what it reports?"
  - "Repository rules and tests: do the docs PATTERN.md and pattern/ name for these kinds of change land in the diff, are changed doc comments in the repository's conventions, and do the changed or new tests meet the test-economy and loosened-check rules (e.g. the switch to reflect.DeepEqual in removal_test.go)?"
---

Seed focus for round 1, drawn from the amended board entry, the commit messages, the diff's file list and the change description.
No finding is prejudged.
