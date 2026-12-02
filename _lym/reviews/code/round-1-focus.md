---
round: 1
focus:
  - "internal/gatecli/farmchoice.go, farmroute.go, farmattempt.go and internal/farmlisten/state.go, accept.go: does the redial wait end for every path, including a farm that never redials, a cancelled context and a second call arriving mid-wait, and can the recorded lost-farm state go stale or race with a reconnect?"
  - "internal/farmwire/heartbeat.go and messages.go: does the lengthened silence bound still detect a dead peer within a bound the rest of the farm code assumes, and is the new Hello threads field compatible with a farm or listener that does not send or read it?"
  - "internal/gatecli/farmroute.go and internal/gateslot/config.go: when a tier run goes to the farm, are {parallel} and GOMAXPROCS taken from gate.farm.tier_parallel or the farm's thread count only on the farm path, and do a local rerun, a farm naming no count and a tier without GOMAXPROCS keep the caller's settings?"
  - "internal/gateslot/config.go, keynames.go, template.yaml: does the gate.farm.tier_parallel key validate its input, take a machine override as gate.farm.listen does, and appear in every place a config key must be registered?"
  - "Docs and comments in docs/gate-farm.md, docs/overview.md and the changed doc.go files: do they match the code's behavior, and do they follow the repository's constraints document and comment conventions without naming the tooling that wrote the change?"
  - "Tests in farmchoice_test.go, farmattempt_test.go, run_test.go, conn_test.go and pairing_test.go: does any edit widen or drop an assertion that existed at the review base, and does any new test duplicate another or compute its expected value as the code does?"
  - "Commit message trailers: does the Root-Cause trailer on fa8086b8a name a defect the diff removes, and does any widened check carry a Loosened-Check trailer with a measured cause?"
---

The answer key is the decision record's board entry alone: keep a loaded farm connected, wait out the redial,
and give a farm host its own per-tier parallel settings.
The Septim re-measure is out of scope there, so a missing measurement is no finding.
