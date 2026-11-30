---
round: 1
focus:
  - "Reported scenario coverage (internal/battencli): the issue has a pass answering 'origin is unreachable' after a crash left the tip commit and other loose objects empty. Trace every git step a catch-up and pass can reach before and after fetchRunForCatchUp, including the other ErrOriginUnreachable wraps in catchup.go and arm.go. Can a corrupt object or bad revision on any of them still be reported as origin unreachable, or without the git error and the ref?"
  - "fetchFailure in internal/fabricengine/codetipsettle.go: how does the ls-remote probe behave across the ways a fetch can fail (network, auth, timeout or stall, missing remote, lock contention, empty origin HEAD, a failure in gitrepo.Repo.Fetch after git fetch itself)? Is each classed and worded correctly, and what does the second remote call cost when origin is down?"
  - "unreadableTips: does the scan find and describe the corrupt cases it should (detached or linked-worktree HEAD, symbolic refs under refs/remotes, annotated tags, corrupt tree or blob or ancestor commit with an intact tip, for-each-ref itself failing on an empty object)? Check this against real git behaviour, and check that the update-ref and fsck advice is correct and safe for each ref kind and for the records store versus the code worktree."
  - "Consumers of the changed errors: follow FetchPairTips and FetchRecords to every caller (battencli codetipsettle.go and catchup.go, drive.go exit codes, dobbyengine catch-up wait and passes, adoptcli). Does each handle ErrFetchFailedLocally as intended, and do the docs and doc comments that describe catch-up refusal still hold?"
  - "Tests: does the new TestHubCatchUp case cover what the diff adds, including a corrupt records ref, the no-unreadable-tip fallback and the unreachable-origin path? Does an existing test already cover part of it?"
  - "Claims in _lym/landing/summary.md and in the Root-Cause trailer, including the Merge danger door and the blast radius 'batten': check each against the diff and against every command that reaches the changed fabric functions."
---

Seed focus for round 1, drawn from the board entry under `## Goal` and the range 42dbd22ee..HEAD.
The entries are questions to settle, not verdicts.
