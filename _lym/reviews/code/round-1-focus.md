---
round: 1
focus:
  - "Staged rule moves in shedadapters (bouncer.go, bouncerdecision.go and the new bouncer*rules.go files): does every seam call, file read and write run on the same branch and in the same order as at the merge base, including which error surfaces first? Check the hard-cap retire path and the replay of a round whose escalation record exists."
  - "The other rule moves (loomshed dependencyawait and redfirstgate, shedengine run, persist and reroute, shedverbs loop, loopwait and step, outcomerules in shedadapters, sheddriver wake restart): is behaviour unchanged, is each moved function free of gate, git and file calls, and does its tier0 table build the package's own fact struct and reach each branch once?"
  - "Deleted tests and rows against D5: is each rule still held by a kept row or flow that would fail if the rule broke? Sample where the stated reason is a line budget or a case past its branch, and where the claimed holder is a rule table that does not drive the shell's wiring."
  - "Loosened-Check trailers against what was actually removed: do all cut and fold commits declare their removed checks (compare the shedengine cut's trailer count with its drop in tests), and does each stated reason and named holder match the tree?"
  - "D5's per-package list in _lym/landing/test-cut-figures.md: does every deleted test have a row, flow or allowed reason, and do the named holders exist and assert that rule?"
  - "D5's kept tests and cases (failed-write tests, the named shedengine and shedverbs tests, the loop process-tree cases, the driver-beat case, the seam and allowlist tests): do all still exist and check what they did at the merge base after folding?"
  - "D4's flows: does each listed flow exist at its tier and assert exported outcomes, records or files? In particular the sheddriver nil row per optional Deps group, the loomshed red-first git cases and the MultiLLM ordering row."
  - "D3 rigs and D8 names: are duplicate helpers left outside the rig files, and does any comment, doc.go or pattern/*.md still name a removed test, helper or fixture?"
---

Seed pass only; nothing here is a finding. The diff is mostly test deletion, with production code changes that are meant to be pure extractions, so the risk sits in two places: a changed read or effect order, and a rule that lost its only test.
