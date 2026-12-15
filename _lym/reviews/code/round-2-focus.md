---
round: 2
focus:
  - "internal/orchengine/watcher_replies.go settleDeferRefusal, with the Creel interface in internal/orchengine/creel.go and creelSeam in internal/orchcli/creelseam.go: when the refusal's withdraw took effect (creel journals the mail as undelivered) but its answer or the following state save was lost, does a later tick still tell a withdrawn refusal from one being read, so the note gate does not stay shut until the handoff timeout? Check that failures of any new creel call are recorded and the tick ends with the phase kept."
  - "internal/orchengine/watcher.go tickHandoff, the two early toIdle returns (a question asked during the handoff, and the handoff timeout): when a refusal was posted and is still unread, is it withdrawn before the phase goes idle, so the orch is not later told an ended cycle is still waiting for its note? Check that a failed creel call keeps the phase so the next tick retries, and that watcher.go stays within its length ratchet in cmd/lym/filelength_test.go."
  - "State.ResumeLineWithdrawn in settleDeferRefusal and clearWithdrawnResumeLine in internal/orchengine/watcher_compact.go: is the flag saved whenever it changes, and is a failed clear retried on the branch where the refusal has been read, without writing state on ticks where nothing changed?"
  - "The stated reason for comparing the turn end with the read time of the refusal (settleDeferRefusal doc comment, the comment above the defer turn event in internal/orchengine/watcher_replies_test.go, and the Note gate bullet in _lym/landing/summary.md): does each match what claudeengine's Stop hook records, given that it appends no turn end when it hands mail out?"
  - "assertRefusals in internal/orchengine/watcher_replies_test.go: does it assert only values Go fills in, and does it still fail when the code posts the note request again instead of the refusal?"
---

Round 2 reviews the fixes to the round 1 findings. Read the whole diff fresh.
