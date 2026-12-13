---
round: 2
focus:
  - "internal/shuttleengine/sendsignals.go commandQueued, the QueuedInputReader capability in internal/shuttleengine/engine.go and its QueuedInput in internal/shuttleengine/claudeengine/session.go: can the queued hint in one capture (a transcript line quoting it, or another queued message) make a command that was taken as a prompt read as queued, so the send returns nil and keeps no pending-send record? Settle how the reading is tied to the sent command and what the tests cover."
  - "internal/shuttleengine/send.go confirmPasted: once a command has been seen queued, what does the send return when the window closes, when the box holds other text and when the box stays unreadable? The Goal's Idea asks that a queued command be waited for until it runs, read through CompactedSince for a compact: settle whether the implemented behaviour answers that and whether any departure is stated."
  - "internal/shuttleengine/send.go retryLanded: for a command with a landing source (clear, compact), consider a retry that arrives after the running turn's Stop and before the command's SessionStart line, and a session start of that source caused by something else (auto-compact, an operator's own command) past the recorded offset. Settle what the retry types in each case."
  - "The descriptions of the pending-send record in pattern/PATTERN-reed-panes.md, the pendingSend type doc in internal/shuttleengine/rundir.go and the typeVerified doc in internal/shuttleengine/run.go: does each agree with the code on who writes the record and on what makes a retry type nothing?"
---

The entries follow the round's open questions: the queued reading, the outcome of a send after that reading, the retry check, and the descriptions of the record.
