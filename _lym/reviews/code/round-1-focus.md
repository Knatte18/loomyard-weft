---
round: 1
focus:
  - "internal/shuttleengine/loginreplaced.go, wait.go, run.go: does the detection of tenter's 'login replaced' end-of-start line match the exact wording tenter v0.7.0 emits, and does it halt only on that cause (no false halts on other tenter endings)?"
  - "Halt reason text (loginreplaced.go, tenting/replacedline.go): does it name the cause (login renewed by another session on the same account) and the way forward (lym loom resume), and do the pane line and halt reason say the same, as the decision requires?"
  - "Scope against the decision: no policy change (grants.yaml untouched), tenter stays v0.7.0, no retry loop and no auto-resume anywhere in the diff."
  - "internal/shuttleengine/claudeengine/loginrenew.go and internal/shedadapters/multillm.go: are the changes needed for this halt, and do both engine paths (claude engine, multillm adapter) reach the same halt behavior?"
  - "wait_test.go, multillm_test.go, fakes_test.go: do the new tests exercise the real changed path (detect, halt, reason) and fail without the fix; check test economy."
  - "cmd/lym/filelength_test.go: was a file-length limit raised or loosened to fit the change, and is that justified versus splitting?"
  - "doc.go edits in shedadapters and shuttleengine: do they match the new behavior and the repository's comment conventions?"
---

Seed focus for round 1, derived from the decision record (halt with a clear reason; no policy change; no auto-resume) and the diff stat.
