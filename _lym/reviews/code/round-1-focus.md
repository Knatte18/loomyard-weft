---
round: 1
focus:
  - "internal/boardengine/queue.go stampReleases and its call in board.go: for each write path that changes an entry's slug, kind or status (rename, promote, merge, upsert-batch, remove and re-add, owner write, replay or sync), does a task keep or gain its release stamp exactly when it is released, so a held or already released task never loses its place?"
  - "internal/boardengine/queue.go queueStamps and MoveInQueue: for tied, created-date fallback, adjacent-second and future-dated times, does every placement leave the order the caller asked for, and does a task released after a move still sort behind the tasks already queued?"
  - "internal/boardengine/queue.go parent scoping (QueuePositions, parentQueue, queueSlots) against ParentBeam and the dobby's own start filter: is the queue the board shows and the move edits the same set and order dobby starts from, front tasks and tasks of other parents included?"
  - "Replay and merge of `released` (internal/boardengine/replay.go and any other field table or entry join): do concurrent releases and moves on two machines resolve to a sound stamp?"
  - "Who may move a task (MoveInQueue's session guard, the queue command's annotation in internal/boardcli/cli.go): does it admit the operator and the orch and refuse every other agent the board entry leaves out?"
  - "Places on every board surface (list, list --text, board files, board.html, view) and the repository docs for a new verb and a new stored field: does each show the queue place, and did the docs the repository's rules name land in the diff?"
  - "Claims in _lym/landing/summary.md, including the Merge danger door and blast radius, checked against what the diff does to board.json and to older binaries that rewrite it."
---

Seeded from the board entry under `## Goal` and a first look at the diff; no verdict is implied by any entry.
