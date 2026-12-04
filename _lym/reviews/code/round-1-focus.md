---
round: 1
focus:
  - "internal/gatecli/farmroute.go, farmchoice.go, farmssh.go: does the new wait stay bounded on every path (no farm, stale start record, failed SSH start), and does a call that does not ask for the farm still run locally at once?"
  - "internal/farmlisten/state.go, run.go, doc.go and farmwire/heartbeat.go: is the listener start time recorded and read correctly (zero value, restart, clock use, state-record compatibility with other binaries), and is FirstDialGrace used consistently?"
  - "internal/gatecli/farm_test.go and farmchoice_test.go: do the new and changed tests still check what their names state, was any assertion or limit loosened without a Loosened-Check trailer, and does the new test avoid duplicating existing coverage?"
  - "Scope against the Goal in the decision record: it offers waiting or starting the farm before fallback; does the diff license each change, including the internal/farmserve/serve.go edit?"
  - "Doc comments in farmdoc.go and farmlisten/doc.go: do they follow the repository's comment conventions and avoid naming the tooling, and does the commit's Root-Cause trailer name the defect the diff removes?"
---

Seed focus for the first round; the answer key is the Goal entry alone, with empty sections after it.
