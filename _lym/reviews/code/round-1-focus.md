---
round: 1
focus:
  - "internal/farmcore/attempt.go and internal/gatecli/farmattempt.go: does the decision moved into farmcore behave exactly as the code it replaced, and does gatecli call it on every path that used the old logic?"
  - "internal/gatecli/farmattempt_integration_linux_test.go (91 lines removed) and the cuts in farmroute, farmdotnet and farmdotnetumask tests: is each removed live assertion still held by a farmcore tier0 row or another test, no looser, and is any removed or widened assertion covered by a Loosened-Check trailer?"
  - "internal/farmcore/attempt_test.go: do the new rows assert independent literal expectations rather than recomputing the code's own result, and do they duplicate an existing farmcore test?"
  - "The change goal asks to share one live farm and one built lym across tests: does the diff share them where the rig allows, or only cut tests?"
  - "Change description and docs/research/speed/test-time-remeasure-2026-12-06/report.md: are the before and after figures from the final commit, two runs per tier against the base, with a sign the measured command reached the changed path?"
  - "pattern/PATTERN-leaf-packages.md, docs/overview.md, docs/research/README.md: does each change follow the repository's own rules and avoid naming the tooling that wrote the change?"
---

Seed focus drawn from the diff stat and the Goal in the decision record, which holds no other sections.
