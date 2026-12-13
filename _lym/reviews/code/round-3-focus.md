---
round: 3
focus:
  - "The goal asks that a hub on another machine is read from its Bolt repository's origin, fetched on the dobby's queue pass, and the parent ruled this in scope for this task. Starting at internal/battencli/foreignwaits.go#readHubBoard, settle whether a waiting entry whose owner machine does not hold the other hub in its record of hubs gets that hub's state, including what the writing machine must record for it (internal/boardengine seedForeignWaits and ForeignEntry, internal/boardcli/foreignhub.go)."
  - "For any fetch of another hub's board, settle whether its git access, locking and cache location follow PATTERN-fabric-boundary, PATTERN-gitrepo-client-boundary and PATTERN-lym-files, and what the wait shows and whether it is retried when the fetch or the decode fails."
  - "Settle whether _lym/landing/summary.md matches the code on which hubs are read, on where the record of other hubs' entries is stored (board.json's foreign_waits against .lym/foreign-waits.json), and on the split of internal/boardengine legacybeam.go out of store.go."
---
The first two entries concern a behaviour the goal names, the third the change description's account of it.
