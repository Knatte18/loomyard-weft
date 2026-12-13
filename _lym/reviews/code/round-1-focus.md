---
round: 1
focus:
  - "Trace the real error chain from the board write inside a `lym batten run` catch-up to `passExitCode` in internal/battencli/drive.go: does `boardengine.ErrPushDeferred` survive every wrap, join and re-format on the way, for every catch-up board write that can produce the failure the decision record quotes? The new TestPassExitCode row builds the chain by hand."
  - "Follow one deferred first pass through `passExited`, `oweCatchUp`, `firstPassExited` and the following ticks in internal/dobbyengine: does the task really start again on the next tick as the decision record asks, and what does the owed catch-up do in between, including when the dobby's own catch-up hits the same held lock or has no board write to retry?"
  - "`syncBoardForStart` starts the sync through `boardengine.SpawnSync`: settle what that call guarantees when it returns, and whether the retry can run while the lock is still held or the commit still unpushed, using up the one retry."
  - "Lifetime of `StartState.BoardSynced`: which paths clear it (a claimed run, exit 0, another refusal, a changed entry fingerprint, `updateStart` deleting the record), and can a stale flag turn a later, unrelated deferred push into an immediate refused start, or can the retry repeat without bound?"
  - "Call-site coverage: does a first pass hit a deferred board push outside the catch-up wrapper, or is exit 83 consumed or enumerated anywhere else (other switches on the pass exit codes, other builders of dobby `Deps`, docs or help that list the codes)? Include continue passes that now owe a catch-up on this code."
  - "The line-limit commit 1e6467981: confirm the move to internal/dobbyengine/worktreegone.go is verbatim, and that the shortened comments in internal/dobbyengine/doc.go and internal/beamcli/dobbydeps.go keep their meaning."
---

The decision record carries only a goal: on this cause the dobby syncs the board, retries the start on its next tick, and mails the orch only when the retry fails again.
Its other sections are empty, and there is no plan, so the diff is measured against that goal.
