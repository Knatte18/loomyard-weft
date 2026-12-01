---
round: 3
focus:
  - "internal/testkit/shuttlefake/usagelimit.go and the gatefixer TestAwait rows that run on its engines: does the diff still add a stand-in for claudeengine's usage-limit reading, activity reading, session signals or account switch that PATTERN-test-stand-ins forbids, and where a stand-in remains, do the commit's Pattern-Departure trailer and the shuttlefake row of docs/research/no-fake-other-modules.md name it?"
  - "internal/shuttleengine/usagelimitwait.go#finishUsageLimitWait and observePause in internal/shuttleengine/wait.go: after a wait whose begin write failed, does the ended interval stay in the record or run.state so that run.deadline does not move back by the wait, on both the send path and the load path, and does a row with a failing record write pin it?"
---

Both entries follow from the open findings of round 2.
