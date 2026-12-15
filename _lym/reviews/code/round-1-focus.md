---
round: 1
focus:
  - "go.mod and go.sum: does the go.sum change hold exactly the v0.7.0 h1 and go.mod sums and drop v0.6.0's, with no other module line touched? Is v0.7.0 the tag the record's Change names (one holding tenter 9dd6a60)?"
  - "Commit message claim that the lym-agent policy in tenter's cli/testdata is the same at v0.7.0 as at v0.6.0, so grants.yaml needs no change: is it backed by the diff or the repository, given the record's Change says to bring the policy's parity with that file at the tagged version?"
  - "Commit message claim that lym uses none of the changed calls (Rule, PathGrant, ReadOnlyPlan, FileIdentity): grep the repository's tenter imports and uses to check it, and check whether any lym code or test relies on the old approved/.lock path."
  - "Record's Change asks that points 1 and 3 (lock-file grant refusal, link under a write or socket grant) be confirmed through the parity and escape tests: does the diff or commit message show that confirmation, or only assert it? Judge this against the rubric's Do not flag list, since gate results are mechanical."
  - "Record's Change says the release notes name point 2 (every tented machine moves to the new tenter build at once): does the commit message cover this, and does it match the record's wording on the lock move?"
---

Small diff: a dependency bump of two files plus one commit message. The review is mostly about whether the message's claims hold and whether the record's Change is carried out in full.
