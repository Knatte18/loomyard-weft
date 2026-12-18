---
round: 1
focus:
  - "internal/battencli/dobbyreads.go and internal/dobbyengine/passes.go: does the new process-free reading for a live llm driver skip a probe pass only when the child is running under a live llm driver, and does the existing Go-lock skip still behave the same?"
  - "internal/battenshed/innerrun_haltquiet.go with innerrun.go, innerrun_binaryrestep.go and innerrun_memory.go: does the spent-revival reading with no due binary re-step match the real revival and re-step conditions, so that no pass that should run is skipped?"
  - "internal/battenshed/innerrun_halted_test.go, internal/battencli/dobbyruns_integration_test.go and internal/dobbyengine/passes_test.go: do the tests cover both new skip paths and their negative cases (a dead llm driver, an unspent revival, a due re-step)? Is any changed test left unrun?"
  - "internal/battenshed/doc.go, internal/dobbyengine/doc.go and internal/battenshed/notice.go: do the doc and notice wording match the new behaviour and the repository's comment conventions?"
  - "cmd/lym/filelength_test.go: does the changed limit have a reason, or does it loosen a check?"
---

The decision record has only a Goal section. The answer key is the two process-free readings it names: a live llm driver, and a spent revival with no due re-step.
