---
round: 1
focus:
  - "D4 lock order and self-waits: with the runner holding the land lock and then the parent lock, check in the code whether anything steps 3 to 7 wait on (the prime lock and pull, the landing pusher's push and its parent reset, the dobby's re-exec) or anything the script itself runs can wait on either lock, and whether the Constraints claim that the order cannot deadlock covers all of them."
  - "D1, D2, D6, D10 attack surface: list every path by which an agent session could reach a release, a script-config write or a `done` without the operator, including the script started with no strand name in its environment (D4 step 7) running tracked code an agent landed, the hub view's release path, and edits to the entry or to entries it waits on; settle whether each Decision states its bound."
  - "D7 hold coverage: check in the code every path that moves a task's work onto its parent or merges it (each recipe's landing, batch leaders, pull requests, front tasks, a beam's own landing, a task under a held beam or project), and settle which of them the hold reaches and whether the record says so for the rest."
  - "D3, D5 and D9 state machine: walk each status an action can be in against each event (release, park, pause, takeover, dead or unclaimed runner, stop, config change, script removed, `replaces_lym` wait, prune, removal) and settle whether exactly one outcome is defined, including a `replaces_lym` success whose installed binary never changes or whose dobby cannot settle."
  - "Facts the design rests on (D4, D5, D10, Constraints): how `internal/runproc` ends a detached process and its script's process group, how a runner leaves the dobby's scope, how the shell ends when the runner dies on each platform lym ships, and what `tools/deploy` does with HEAD moved, a dirty tree or a release key; settle whether each is true in the code and pinned in the record with its evidence."
  - "Acceptance criteria against D2 to D9: find each behavior a Decision states that a reviewer would have to infer (for example the step limits, the older-build tolerance, the settle-time and report contents), and check each test the criteria ask for against the test-economy rule."
---

Seed focus for round 1, set from the decision record and support log. No verdict is implied by any entry.
