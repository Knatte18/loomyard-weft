---
round: 2
focus:
  - "internal/gatefixer tests (await_test.go, fixture_test.go) and spec: do the usage-limit hold rows drive the real shuttleengine runner and its own record writer, with no hand-edited run.json and no scripted stand-in for `HoldAtUsageLimit`, and does production pin that the runner satisfies `gatefixer.UsageLimitHolder`?"
  - "internal/websterengine/planfixer.go FixPlanAwait and verifyfixer.go FixVerifyAwait: does each `gatefixer.Deps` carry a `Starter` that holds a usage-limited fixer before it is classified dead?"
  - "internal/shuttleengine/wait.go Wait, `limitWaits` case: when one read holds a usage-limited turn end and a later turn start, does the wait end at once with no resume sent?"
  - "internal/shuttleengine/usagelimitwait.go beginUsageLimitWait and finishUsageLimitWait with wait.go observePause: after a failed record write, do the run's own deadline and the recorded waits agree, and does the doc state what holds?"
  - "internal/shuttleengine/usagelimitwait.go HoldAtUsageLimit and usageLimitIntervals: after a sent re-send whose end-of-wait write fails, is the fixer still held, and does an unended wait count up to the window's end as the UsageLimitWaitWithin docs say?"
  - "Test coverage of the diff's new branches: gatefixer newestTurnEnd session-signal path, the load-path wait's deadline, stop and turn-start cases, shuttleengine pause-held and failed re-send paths, and sheddriver tackler re-entry pause extension with an unreadable pause record."
---

The focus lists where round 1 found defects; each entry is a question to settle against the diff as it stands.
