---
round: 1
focus:
  - "Trace every push and notice reachable from HandOverOwnedElsewhere, HandOver and PushRun (HandOverTips' tag and tip pushes, the pair push, the prime takeover pass, any retry or failure-record path in fabricengine): does each receive the caller's BackoffSleep and Notifier, as the new doc comments say, or does any still sleep for real or read the installed notifier?"
  - "Trace the pushes behind SetOwners and Board.SetStatusPushed: does Config.BackoffSleep or OwnerRequest.BackoffSleep reach every retry loop on those paths, and does any other Config consumer or Board construction drop or misread the new field?"
  - "TestHandOverOwnedElsewhere, TestPushRun_HandsOverOnATakeover and their rows now run in parallel: is any process-wide state they or the code under them touch (installed notifier, environment, working directory, package variables, process signalling, shared fixtures or recorded notice slices) unsafe to share?"
  - "Rows that installed a capturing notifier before and now pass none or a discarded recorder: does each still check what its name states, and can any now reach a real or differently behaving notifier?"
  - "The amended board entry asks for stub sleeps through existing seams and for the notifier to be passed in only if that is a small change: does the diff's new surface (Config, OwnerRequest, RunPush, HandOverRequest fields, the HandOverOwnedElsewhere parameter that reads only two RunPush fields) stay within that, and do the production callers behave as before?"
  - "Is the newly added passthrough behaviour, including a failed push's notice and the hand-over notice going through a supplied notifier and the nil fallback to the installed one, covered by a test?"
  - "Check the change description against the diff and the commits: its cause and timing claims, its before and after figures, its statement of which tests are parallel and why the others are not, and whether the Merge danger blast radius names everything the diff can break."
  - "Do the new and changed doc comments, and any repository document describing these functions or the hand-over notice, match the behaviour and the repository's own conventions (constraints document included)?"
---

Seed focus for round 1.
The change adds test seams to production push paths, so the weight is on whether each seam reaches every wait and notice it claims to,
and on whether the newly parallel tests are safe and still check what they did.
