---
round: 1
focus:
  - "internal/fabricengine/hostgit.go, hostgitrequest.go and internal/strandbroker/handler.go: with the start check skipped for a stage or a commit, trace every step from OpenHostGitFor through the facts read, the admission and RunHostGitOperation to the first confined run. Under an unapproved, missing or timed-out policy, is anything changed or run unconfined before it, and does the caller get the same refusal and way forward, check-timeout included?"
  - "internal/fabricengine/hostgitrequest.go runHostCommit and hostgit.go commitTree: the tree is now written once and that same tree is committed. Does every guard the former HostGit.Commit path applied still hold, and do the empty-commit judgment, the ref compare-and-swap and the other callers of Commit behave as before?"
  - "internal/fabricengine/broadhostgit_linux_test.go and the policy-refusal behaviour: do the tests cover the stage path as well as the commit path with an unapproved policy, and would they fail if the refusal stopped coming from the confined run?"
  - "The answer key's Idea section against the diff: which of its asks (one round trip for stage and commit, facts read in-process, checks only for the operations that need them, one git process, logging after the answer, hooks measured apart, before and after figures) are met, and is each one left out accounted for in the change description or a departure?"
  - "internal/gitshim/doc.go, internal/fabricengine/doc.go and the commit messages: are the timing figures and the claims about tenter start counts and costs consistent with each other and with what was measured, given the earlier figure for the whole commit is kept beside a new figure for the host's part only, and does the measurement exercise the changed path?"
---

Seeded from the decision record and the diff; no verdict is implied by any entry.
