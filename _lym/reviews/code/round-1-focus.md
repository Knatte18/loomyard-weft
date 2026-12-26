---
round: 1
focus:
  - "internal/shuttleengine/paneinputs.go dismissStartupGate and Run.dismissed: walk the sequences move, lost move, repeated move, Enter, lost Enter and second gate, including a capture taken before the pane redraws and a failed or partial send. Can an Enter still reach a refusing option, can a repeated move carry the caret past the accepting option, and does the dismissal gap ever hold back an Enter it should let through or let through one it should hold?"
  - "internal/shuttleengine/wait.go awaitStartup, startupTickCap and the probe backoff, plus internal/shuttleengine/accountrelaunch.go: now that dismissing a gate takes at least two probes, does every path that drives the startup probe get the second step inside the same startup deadline, at short timeouts and with a long poll or backed-off interval?"
  - "Runner.AcceptStartupGate changed its bool from sent to confirmed: check every caller, including internal/creelcli/smoke_llm_test.go, and whether each loops correctly over a move followed by a confirm."
  - "claudeengine and codexengine TrustDismissSequence: does each decide caret and accepting-option position correctly on every gate layout it recognizes, so that Enter is returned only when the caret stands on the accepting option (option order, adjacency, stale scrollback above the live gate)?"
  - "internal/shuttleengine/claudeengine/start_test.go gatedPane and the edited unit tests: does the test model the reported failure (Enter on the refusing option after a lost move) and would it fail against the old code; does anything still cover what the replaced test and the removed SettleMS expectations covered?"
  - "Comments and docs about gate dismissal (doc.go, engine.go, paneinputs.go, run.go, wait.go): do they all match the one-step-per-probe behaviour, and is any statement of the old move-plus-Enter or once-per-gap rule left stale?"
---

Seeded from the decision record and the single commit in the reviewed range.
