---
round: 1
focus:
  - "internal/gatecli/tierrun.go withTimeoutMin: trace the awake-time accounting across the first reading, scheduling delay on a loaded host, a suspend that falls inside or between polls, and a platform whose monotonic clock counts through a suspend; settle whether a hung tier can outlive its bound or suspended time can still be charged."
  - "Suspend exclusion beyond the tier bound: do other limits a suspended tier run passes through (the build step, the copies prebuild, test_timeout_min, outer waits or ceilings of the same call) still charge suspended time in a way that leaves the first half of the board entry unmet?"
  - "internal/gatecli/only.go markedInTargets and targetNamesDir: which accepted target spellings and module roots (-C, a tier0 dir below the root, `.`, `./...`, trailing slash, absolute or parent-relative paths, import paths) match the packages go test would run, and what does a call report when one of several targets matches no marked package?"
  - "Keeping scope `marked` beside explicit targets: follow request.targets through every later consumer of a marked call (withGateScope, listed tier invocations, the guard step, held names, run records, site labels, flag refusals) and settle whether each still behaves correctly."
  - "A caller's `-run` or other filter after `--` on a narrowed marked call: does the call run the selected test, report what it ran, and match the board entry's measuring-call case, including a test name that is not among the marked ones?"
  - "The way-forward text in the new refusal in only.go, the --copies refusal in run.go and the added step in contracts/stencils/darn/darn-fragment-make-change-gated.md: is each named command accepted by flagShapeRefusal and the tier planning for the agent that reads it, and does it run the test it promises?"
  - "Tests that existed at the review base and changed (TestWithTimeoutMin rows, the `--gate upkeep ./heldpkg` row in scopes_integration_test.go): weigh them against the rubric's Loosened checks and Tests-still-check-what-they-say bullets, with the range's commit trailers."
  - "Docs and help text for the changed behaviour (internal/gatecli/doc.go, cli.go long help, internal/gateslot/template.yaml, pattern/PATTERN-test-speed.md, comments in scope.go and only.go) and the change description's claims, including its Merge danger door and blast radius: do they agree with the code?"
---

The seed pass read the decision record, the commit log, the change description and the diff.
The decision record holds only the board entry under `## Goal`, with no added entries, so that entry is the measuring stick.
The entries above are places to settle questions, not findings.
