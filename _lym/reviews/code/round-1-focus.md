---
round: 1
focus:
  - "Scope against the decision record: compare the Aim (a few broad flow tests, as 42172d7c2 did for internal/fabricengine) and both Done-when items with what the diff does to internal/boardengine. Which test files and fixtures were left as they were, and does the change description account for it?"
  - "The git-call target: the record asks for at least a halving of the package's git calls per tier run, and the change description says it did not measure this. Settle from the diff's fixtures whether the target is plausibly met, and whether the description's claims about where the git processes come from hold."
  - "Dropped assertions: for each removed row or check (raddlefile, raddleback, pruned, removedraddle, the repo_advanced mutation, the folded sync test, the SetStatusPushed success row), check that the named surviving test really asserts the same behaviour, reading the fabriccore tests named, and that no removed assertion goes unnamed."
  - "The shared hub in TestReconcileOrigin_EndedRuns: with more cases on one hub and one reconcile, check that each surviving row can still fail for the reason its comment or subtest name gives, including removed with the earlier-snapshot tag and mine with its local-only commit."
  - "The Bolt replay case merged with the failed-push case: check that setup the old cases relied on (the replayer install, the reconcile helper each used, failed-push records present during the replay) is still in place, and that the combined test still checks what its name says."
  - "The one-repository case of TestBoltReplayByEntry: check that a plain clone pushing the board ref still exercises the same rejected-push and replay path as the second wired hub did."
---

Seed focus only; no round has been reviewed yet. The entries name where to look and do not judge the change.
