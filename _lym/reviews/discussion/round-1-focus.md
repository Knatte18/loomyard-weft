---
round: 1
focus:
  - "D5 against the code of the teardown paths (internal/fabricengine/pendingteardown.go, housekeeping.go, the detached child and CleanupRemoteWarp): does the pending-teardown record cover every path on which this machine still has a local archive tag to push, is it written and removed as D5 says, and what does D5 do when origin's tags or branches cannot be listed?"
  - "D3's selection bounds against how a teardown orders its tag push, records branch delete and local cleanup, and how Add replaces a tag: can a tag that something still needs pass all three conditions, on either hub layout? In a one-repository hub, check that the records store's namespace and the archive/ prefix cannot reach the code store's tags that Scope excludes."
  - "D3 and D5 age rule: a tag is dated by the run's last record commit, so an idle pair's fresh tag can expire at once. Is that consistent with what the key's name, the template comment D1 prescribes, the Goal and the PATTERN change tell the operator the retention protects?"
  - "D4 and the Constraints git facts: is every behaviour of git push the design rests on stated with its observed result and pin, including per-ref outcomes in one leased multi-ref delete push, and a leased delete of a ref already gone from origin? Is the existing push round and remote-refs lock that D4 names able to carry a leased tag delete?"
  - "D2 against internal/dobbyengine/boltsquash.go: do the gating, retry, once-per-day memory, loop binary check and event rules hold as stated, including an unknown root owner, a dobby restart, and an attempt that lists origin but whose deletes all fail? What bounds which machine can delete on origin?"
  - "Acceptance criteria for D1 to D5: does each name a test intent and tier that can reach the changed path (the moved-tag step between read and delete, the gitrepo test's batch-count wording, D5 reached through a removal's compaction, D5's other keep conditions), and do they ask narrow tests where one broad test would hold?"
---

Seed for round 1.
The design adds an irreversible delete of shared refs on origin and a second deletion rule for local copies, so the focus is on the bounds of those deletes, the facts they rest on, and whether the acceptance criteria reach them.
No source code was read for this seed; each entry is a question to settle, not a finding.
