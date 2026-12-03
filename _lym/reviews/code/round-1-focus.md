---
round: 1
focus:
  - "Coverage across the merge of tests in internal/hubreconcile: map each deleted test's assertions (including reinterpret_integration_test.go and the 'Behaviours the deleted tests pinned that nothing still reaches' list in _lym/landing/summary.md) to what holds them in the new flows or tier-0 rows. Which unreached behaviours guard against landing wrong code, losing data or corrupting a record or run state, and does any test still catch their break?"
  - "Loosened checks: compare the assertions of tests that exist at the review base with their counterparts in ensure_integration_test.go, accountletters_integration_test.go and ensure_crossmodule_integration_test.go. Is any assertion removed or widened with no equally strict holder, and without a Loosened-Check trailer?"
  - "Shared-walk validity: in the broad flows, do fixtures sharing one walk or one hub still isolate the behaviour each test name and doc comment states? Could an earlier step or a sibling fixture make a later assertion pass vacuously?"
  - "Process-wide state: in testmain_integration_test.go and the flows, check that installing heddle's worktree seam and the test-only reinterpretation once, unmarkReinterpretation, and any swapped notifier or seam are safe under t.Parallel, are restored where swapped, and cannot leak into tests that do not expect them."
  - "Rule split: does errors_test.go test the message and warning rules through independent expected values rather than recomputing them as the code does? Does any case it claims to hold at tier 0 still need a real hub, and do any new rows duplicate other coverage?"
  - "Scope against the Goal: it applies the cut to both internal/hubreconcile and internal/farmlisten. Check farmlisten's tests against the Wanted bullets and judge whether leaving the package unchanged satisfies them, and whether hubreconcile's remaining narrow tests over real repositories match the requested shape."
  - "Change description against the diff: verify its counts, its per-test descriptions, the 'Production code is unchanged' claim, the before and after measurements (both packages, run conditions, the claim about the default budget) and the Merge danger lines."
  - "Tooling names: read the change description and the diff's comments and commit messages for repository-external tooling names or references to other work, as the rubric's 'Names of the tooling' bullet defines it, separating names the repository holds as its own subject."
---

Seed focus for round 1.
The diff is test-only by its own account, so the main questions are what the narrow-to-broad merge preserves and whether the description of it holds.
