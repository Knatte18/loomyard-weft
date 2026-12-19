---
round: 1
focus:
  - "D11: can a run session perform `go run ./cmd/testtiming -redundancy` as written? Check what the command starts against the run limits and the raw go test refusal, what evidence shows it reaches the three named packages, and where its `-pkg` section-rewrite behavior is pinned."
  - "D9: does each prescribed figure come with a command a run may use and evidence that it measures the changed packages? Check the tier1 whole-package run, the `git_calls` read from `lym gate report`, the before run's ordering, and the baseline behavior and `lym gate baseline raise` against `PATTERN-test-speed` and the run limits."
  - "D1 and D2: do the decisions rest on facts left for Plan to find? Check the open-ended list of moved rule families against the code of both packages, and whether every named rule can be expressed over plain facts in the core without changing the order or number of reads."
  - "D3: do the premises hold? Check the stand-in exemptions claimed for the clock, id source, `MasterHandle` script and gate closures against `PATTERN-test-stand-ins`, and whether every behavior now proved through `fakeGit`, `fakeIndex` or `fakeDelta` can be reached by a core row or a real-git flow."
  - "D4 to D7: can the stated rigs, flows and deletions coexist with the code as it is? Check the external-package rig against tests that need unexported access, the fate of the tier2 and tier3 helpers, and whether any rule or guard a to-be-deleted test proves has no home in a row or a listed flow."
  - "D5, D6, D8 and the acceptance criteria: does each requested test pass the test-economy rule, and does the criteria list name each added test's intent and tier and each doc statement the change must make true?"
---

Seed for round 1, taken from reading the two artifacts and the rubric only. No code was checked, so each entry is an open question.
