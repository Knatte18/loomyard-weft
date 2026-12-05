---
round: 2
focus:
  - "internal/gatecli/farmroute.go, rerunOnLocalSlots and its callers: for each way the local slot acquire (acquireSlot in internal/gatecli/run.go) or the local build (runBuild in internal/gatecli/build.go) can fail or refuse, does the call's stdout carry exactly one JSON document, and does the void cause name the true reason?"
  - "internal/farmserve/handoff_integration_linux_test.go, the subtest where a second start joins the running server: would it fail on a machine of any thread count if a start naming no -slots sent its resolved default count and so drained the server?"
  - "The drain on another named slot count: do the drain refusal in internal/farmserve/scheduler.go, docs/gate-farm.md, the package doc in cmd/lymfarm/main.go and _lym/landing/summary.md each describe what handOff and answerHandoff do, including that a start naming no count joins?"
  - "_lym/landing/summary.md, the Merge danger section: do the door and blast radius match what the diff can break, given the slots field added to farmwire.Handoff?"
---

The entries cover the two areas the loop has worked in so far: the local budget re-run and the slot-count drain.
