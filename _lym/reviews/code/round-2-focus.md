---
round: 2
focus:
  - "In docs/research/neve-gate-parallelism-bench.md (preamble) and the neve-gate-parallelism-bench entry of docs/research/README.md: do the status and outcome lines match each other and what this change does, as PATTERN-research-preamble requires? The change raises the answer cap of the caller strand in TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker (internal/creelcli/smoke_broker_test.go) from 3 s to 30 s, the window the study's finding 4 reports as failing; it does not itself decide whether Neve's fallback goes to -p=8."
  - "In the commit messages of the reviewed range: does a Loosened-Check trailer name the raised limit (the caller role's keep-warm cap in TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker, 3 s to brokerLoadedCap, 30 s) and a measured cause, and does the cited cause match what docs/research/neve-gate-parallelism-bench.md finding 4 records?"
  - "In _lym/landing/summary.md: check each statement against internal/creelcli/smoke_broker_test.go, namely the number of starts that assert a call ends at its cap, the names of the roles given the loaded cap, any claim about how long the test takes, and whether the description says which changed test was or was not run and with what call."
---

The entries point at the research preamble and index, the commit trailers and the change description, which are where this round's fixes are expected to land.
