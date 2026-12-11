---
round: 2
focus:
  - "docs/research/bug-hunt-sessions.md files the fault orch-usage-limit-lost-on-save, which this diff fixes. Settle whether the outcome in that study's yaml preamble and the `Outcome:` line of its entry in docs/research/README.md both name the fault as fixed and still match word for word, as PATTERN-research-preamble requires. Also settle whether the study's status and the clause about the faults not yet acted on are still accurate."
  - "internal/orchengine/watcher.go, the comment above the restart branch near the moved `w.cursor = next` assignment: settle whether the comment is true of every restart path, including the failed restart in restartOnTurnEnd, which sets WatcherExit and saves the tick's state (internal/orchengine/restart.go around lines 87-88)."
---

Both entries come from findings that are open in round 1. The code ordering change itself was driven across all of its paths and holds.
