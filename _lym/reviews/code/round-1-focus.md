---
round: 1
focus:
  - "internal/pairteardown/claim.go and claim_test.go: the finalizeDone change and the tier0 tests that replace the board-claim steps; settle whether the status-history, batten seed and batten status reads behave as the old tier2 steps showed, and whether the one remaining real-board-write step still covers the write."
  - "internal/pairteardown/teardown_integration_test.go: the old TestRun_TeardownScenario split into shared-pair refusal steps and two removal tests; settle whether every behaviour the old scenario pinned is still asserted somewhere, whether any assertion was loosened or dropped, and whether the parallel tests share state."
  - "internal/boardcli/serveopen.go, serveopts_test.go and serve_linux_integration_test.go: runServe extracted for a tier0 test with a short lock wait; settle whether production lock-wait behaviour is unchanged, whether the tier1 test still covers real server start and reuse through two opens, and whether the copied hub template is isolated between tests."
  - "Commit messages and docs/research/speed/test-time-remeasure-2026-12-06/report.md: the decision record asks for before and after figures from two runs per tier; settle whether the change description and report carry them, and whether each figure comes from a command that reached the changed tests."
  - "_lym/landing/summary.md: check its claims, its Merge danger door and blast radius, and any naming of the tooling in repository documents the diff adds or changes."
---

Seed focus from the diff stat and commit messages; the decision record's Goal is the only answer key.
