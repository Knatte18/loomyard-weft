---
round: 2
focus:
  - "In the spent-fixers stop reason (spentFixersCause in internal/weaverengine/verify.go, rendered through RenderVerifyGateFailure in internal/runplan/verifyreport.go, bounded by clipBytes in internal/weaverengine/run.go): does the log location survive the bound when several identities fail and the card hint is long, and do the function's comment and the dirty-tree case (no log path) agree with what the code writes?"
  - "In finishRun in internal/weaverengine/run.go and the spent-fixers reason: does the reported number of fixers match how many ran, including when a fixer's spawn fails (SpawnOrAttach, resumeFixers) and across a re-entry, and do the comment in verify.go and the matching bullet under Design decisions in _lym/landing/summary.md say what is counted?"
  - "Does the doc comment of RenderVerifyGateFailure in internal/runplan/verifyreport.go agree with the text the function writes, including the watchdog-quit and dirty-tree shapes, and is the text of RenderVerifyGateFindings unchanged?"
---
