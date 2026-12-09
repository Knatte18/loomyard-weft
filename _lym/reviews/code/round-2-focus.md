---
round: 2
focus:
  - "internal/runpusher/run.go awaitInterval: with a wait that returns slightly after its deadline, as the production timer wait does, does a first attempt and an overdue attempt ever reach a push without a push-now mark, and does the test's fake wait exercise that overshoot?"
  - "internal/runpusher/run.go recordAttempt and awaitInterval: is LastAttempt stamped so that a target that stays owed pushes once per push interval rather than every second round?"
  - "internal/gitrepo/pushround.go: where do the round's request, outcome and temp files live, and does PATTERN-lym-files permit that place, in its text as the branch leaves it?"
  - "internal/gitrepo/pushround.go pushInRound: is the request file written before or after pauserecord.Admit, and can a process held by a pause have its push sent by another process's round?"
  - "internal/gitrepo/pushround.go runPushRound and pushBatch: when one queued refspec's source no longer resolves, do the other refs of the same round still push, and does a request dropped as unreadable ever leave its holder looping without an outcome?"
  - "internal/gitrepo/push.go PushTag, DeleteRemoteBranch, DeleteRemoteBranchLeased, UpdateRemoteBranchLeased, called from the teardown's archive and destroy paths: do they join the push round, and does the change's goal or any recorded ruling narrow the goal to plain branch pushes?"
  - "internal/gitrepo/pushround_integration_test.go: does a row cover a client-side rejection and a no-line failure inside a push of several refs, and what tracking refs does recordLandedPush write for each?"
  - "pattern/PATTERN-pair-remote.md and pattern/PATTERN-daemon-wakeups.md: do the teardown weft-push wording and the pusher interval-wait entry agree with the round behaviour the diff adds?"
---

Targets round 2, after the fixes to the round 1 review.
