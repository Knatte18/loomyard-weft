---
round: 4
focus:
  - "Stand-ins: internal/testkit/shuttlefake/usagelimit.go holds UsageLimitEngine and UsageLimitSignalEngine, and internal/shuttleengine/usagelimitwait_test.go holds limitWaitEngine, limitReadingEngine and stopReed. Does any of them still script an answer that claudeengine or reedengine fills in production, and if so does a commit of the range carry a Pattern-Departure trailer naming PATTERN-test-stand-ins and the types, with their rows in docs/research/no-fake-other-modules.md and docs/research/no-fake-other-modules/shuttle-reed.md? Or are they gone, with the usage-limit rows driven through the real engine over a recorded case?"
  - "Dropped wait: in internal/shuttleengine/usagelimitwait.go, finishUsageLimitWait keeps an ended wait the record did not take. Does that wait survive a later successful write through updateRelaunchRecord in stop.go, which replaces run.state with the disk record, so that observePause in wait.go never moves run.deadline back? Cover the second limit's beginUsageLimitWait, a relaunch mark, and the load path where endLoadLimitWait adds the wait to deadlineExcluded. Does a row pin a successful write after a failed end write?"
---

Both questions cover the keys still open after round 3.
