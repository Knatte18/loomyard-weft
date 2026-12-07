---
round: 2
focus:
  - "Read-only launch on each engine: in internal/shuttleengine/codexengine (Prepare, guards.go, doc.go, manifest tests) and internal/shuttleengine/claudeengine/settings.go, can an answerer on either engine write anything but its verdict file, and does pattern/PATTERN-engine-parity.md match both the code and the task's declared PATTERN changes?"
  - "Answerer lifecycle in internal/autonomyengine/answerer.go (offerAnswerer, settleAnswerers, settleAnswerer, relayAnswer, the hand-on path): on a refused relay, a failed record update or removal, a module restart or a run leaving the dobby, is each held question answered or handed on exactly once, with no answerer strand left running?"
  - "Read-only write row in internal/shellguard/readonly.go: which redirect and other write forms does it let through, and what do the changes to its shared helpers do to the other rows?"
  - "Orch instructions in contracts/stencils/autonomy, contracts/orchrole and docs/overview.md: does any line ask the orch for its own autonomy level, and is every rule of the removed role-autonomy.md that the task did not ask to drop still carried somewhere?"
---
