---
round: 2
focus:
  - "internal/fabricengine/tentrecords.go commitOwnRecordsOnHost and its callers (commitRecordsPathsHeld in commitweftpaths.go, CommitEmptyWithTrailers and commitWeftLocked in recordsgit.go): settle whether every error path of the host routing, including a failed lymcwd.ResolveWorktree of LYM_WORKTREE, stops the caller instead of falling back to an in-process commit from the tent, and whether the routed flag's doc still matches."
  - "internal/creelcli/smoke_broker_gitshim_test.go and the broker Handler.gitFacts switch: settle whether a test sends a records commit through the broker handler and asserts it lands on the records branch, leaves the code branch tip unchanged, and is served as a records-commit operation."
  - "internal/strandbroker/decidegit.go refuseEmbedded and internal/fabricengine/hostgitrequest.go RunHostGitOperation: settle whether the refusal and moved-branch texts a records commit returns to a lym verb's caller name steps that caller can take."
  - "pattern/PATTERN-tent-git-writes.md, PATTERN.md, docs/overview.md and _lym/landing/summary.md: settle whether each describes the records commit consistently with what the diff changes."
---

Focus entries restate sites only; none caps severity.
