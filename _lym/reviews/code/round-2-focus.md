---
round: 2
focus:
  - "The record of other hubs' board entries (internal/boardengine/foreign.go, foreignRecordPaths and Refreshed; its readers in Dependencies and RenderToDisk; the cache list in pattern/PATTERN-lym-files.md): settle where each fact that decides a task start or a tracked README render is stored, and whether a fresh machine, a lost .lym or an entry pruned on the other hub yields the same answer. PATTERN-lym-files says nothing a run, the orch or a landing depends on lives only under .lym."
  - "If any of that state is tracked in the Bolt checkout: settle whether every write of it runs under the board's critical section and reaches the board's commit and push, and whether internal/lymdirs and internal/fabriclayout name it as tracked."
  - "DobbyForeignWaits (internal/battencli/foreignwaits.go) and RefreshForeignRecord: settle whether a failed Board.Rerender after a changed refresh is retried on a later tick, and whether that tick's orch lines are still handled."
  - "ForeignRecord.Refreshed (internal/boardengine/foreign.go) against metBelow (internal/boardengine/dependency.go): settle whether another hub's entry, a plain project included, reads done exactly when that hub's own board counts the dependency met, and what a missing slug reads as."
  - "daemon.foreignWaits (internal/dobbyengine/foreignwaits.go): settle what the told memory holds across gone, open and gone again, and what repeats on each tick when a state read or write fails."
---

The entries name the sites where round 1's gating behaviour sits, so the next round checks the changed text afresh.
