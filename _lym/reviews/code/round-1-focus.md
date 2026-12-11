---
round: 1
focus:
  - "internal/gatecli/farmchoice.go farmDependencies, against what the farm side does with the lease request: a language is added to toolchains when its dependency read returns no error. Settle whether a read can succeed with zero dependencies for any farm language, and whether the farm then still puts that language's programs on PATH."
  - "The farm's preparation path (the listener and farm-side code that readies each language, and the pairing in internal/gatecli/farmssh.go): settle what decides that a toolchain program is on a farm run's PATH, and whether 'the request carried that language's dependencies' matches it, both for a program present without dependencies and for one absent despite them."
  - "Prose that describes which skips fail a farm pass or what gate.farm.toolchains adds (internal/gatecli/farmdoc.go around the dependency and skipped-test paragraphs, docs/gate-farm.md around the same, docs/overview.md, docs/typescript-hub.md): settle whether each still agrees with the changed behaviour."
  - "internal/gatecli/farmchoice.go placeTier and internal/gatecli/farmroute.go placeRun/runFarm: settle whether every path that yields a farm placement, and every farm result judged for tool skips (including reruns and moved waits), receives the toolchains of the request that was actually sent."
---

The change is one commit in internal/gatecli. The answer key is the decision record's Goal alone, with no plan.
