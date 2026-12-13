---
verdict: APPROVED
findings:
  - id: F1
    carries: F3
    severity: MEDIUM
    class: scope
    location: internal/battencli/foreignwaits.go#readHubBoard
    summary: "The goal asks that a hub on another machine is read from its Bolt repository's origin, fetched on the dobby's queue pass; readHubBoard still reads only a hub this machine's record of hubs holds. The case does arise: a write on machine A names a hub A lists, while the waiting entry's dobby runs on its owner machine B. On B creelcli.HubPathOf fails, so the wait reads unread forever and the task never starts. The change description's design decision 'Only hubs on this machine are read' rests on the false premise that the case cannot arise, and its decision 'The record is a machine-local cache, not a tracked file in board.json' no longer matches the code, which stores the record in board.json under foreign_waits."
    fix: "Build the origin read the goal asks for, in this task, since the parent ruled F3 in scope. (1) At the write that adds a dependency on another hub's entry, record that hub's repository in the record kept in board.json. Do it in boardengine's seedForeignWaits/ForeignEntry, with a new field such as `repository`, filled through a new Config seam wired in internal/boardcli/foreignhub.go. `lym creel hubs` already reads a hub's GitHub repository from its origin remote (internal/creelcli/hubsverb.go), so the write side can resolve it. (2) In internal/battencli/foreignwaits.go readHubBoard, when creelcli.HubPathOf does not resolve the shortname, fetch that repository's board ref into a cache under the hub's board-level .lym. Name the cache path in internal/lymdirs and internal/fabriclayout. Run the fetch only through internal/fabricengine/gitrepo, under the remote-refs lock, per PATTERN-fabric-boundary and PATTERN-gitrepo-client-boundary. Do it on the dobby's start step, which already calls DobbyForeignWaits, so no polling of its own is added. Then read board.json from the fetched tree with boardengine's decoder. (3) In _lym/landing/summary.md, replace the design decision 'Only hubs on this machine are read' with the origin read. Replace 'The record is a machine-local cache, not a tracked file in board.json' and the 'It is a .lym cache beside the board' line with what the code does: board.json's foreign_waits holds handle and state, and .lym/foreign-waits.json holds only the unread marks and the owed render. Add that legacybeam.go was split out of store.go for the ratchet. Unverified: which fabricengine or gitrepo call fetches a foreign repository's board ref into a scratch tree, and how the Bolt repository URL derives from the owner/repo `lym creel hubs` prints; the fixer reads internal/fabricengine and internal/hubregistry before choosing."
prior:
  - id: F1
    status: resolved
    answer: "Handle and state now live in board.json's foreign_waits (store.go storeFile.ForeignWaits), written inside boardCriticalSection by RefreshForeignWaits and by seedForeignWaits, and carried by the board's sync and by replay's changeForeignWaits. Only the unread marks and the owed-render count stay in .lym/foreign-waits.json, the split F1's second option allowed. A fresh machine or a lost .lym gives the same start decision, and a pruned entry seen done stays done (TestForeignWaitsOnTheBoard's last step)."
  - id: F2
    status: resolved
    answer: "RefreshForeignWaits writes RenderOwed before the save and clears it only after a render that wrote the files; while it stands, the next refresh saves and renders again even when the record is unchanged. DobbyForeignWaits returns the waits beside the render error, and daemon.foreignWaits still posts their lines (TestForeignWaits' failed-read tick)."
  - id: F3
    status: open
    answer: Carried as F1; the origin read is still not built.
  - id: F4
    status: resolved
    answer: "Refreshed now counts a project done when isDone holds or that hub's Dependencies.met holds, reopening a plain project a later member holds open; rows ProjectWithEveryMemberLandedIsDone and LandedProjectWithALaterMemberReopens pin it."
  - id: F5
    status: resolved
    answer: "seedForeignWaits reads the other hub's board at the write through Config.ForeignEntries, wired in boardcli/foreignhub.go, so the write's own render names the entry by handle (assertWaiter after SetDeps expects ten:T3)."
  - id: F6
    status: resolved
    answer: "told keeps only listed waits whose state is not open, so gone, open, gone again posts the gone line twice; TestForeignWaits' last step pins it."
  - id: F7
    status: resolved
    answer: "The memory is written before any post and a failed write posts nothing, so no line repeats while writes fail; the ReadState and UpdateState failures go through the foreignWaitMemory episode."
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
---

### [MEDIUM] The origin read of a hub on another machine is still not built

**Location:** `internal/battencli/foreignwaits.go#readHubBoard`

**Issue:** The goal's bullet "a hub on another machine from its Bolt repository's origin, fetched on the dobby's queue pass" has no code.
`readHubBoard` resolves the shortname only through `creelcli.HubPathOf`, which reads this machine's record of hubs.
The change description argues the case cannot arise because `lym creel hubs` lists only this machine's hubs.
The check runs on the machine that writes, though, and the read runs on the machine whose dobby drives the waiting entry, its owner machine.
When the two differ, the wait reads `(unread)` forever and the task never starts.
The parent ruled F3 in scope, so it is carried with class `scope`.
The same change description still says the record is a machine-local `.lym` cache and not a tracked part of `board.json`, which the round-1 fix made false.

## Focus answers

- **Where each fact is stored.**
  The handle and state that decide a task start live in `board.json` under `foreign_waits`.
  `Store.Load` reads that key, `Store.Save` writes it through `ForeignRecord.stored`, and `DependenciesAt`, `Board.Dependencies` and `RenderToDisk` read it through `readForeignRecordLogged`.
  Only the unread marks and `RenderOwed` sit in `.lym/foreign-waits.json`.
  A fresh machine, a lost `.lym` or an entry pruned on the other hub after being seen done gives the same start decision.
  The tracked README's `(unread)` suffix still comes from the machine-local marks, so two machines can render that suffix differently.
  Round 1's F1 fix explicitly allowed the unread mark in the cache, and this incremental round raises only BLOCKING new findings, so it is not raised.
- **Tracked writes.**
  `RefreshForeignWaits` and `seedForeignWaits` both write inside `boardCriticalSection`.
  A changed record goes through `store.Save`, the render and `spawnSync`, and replay merges it in `changeForeignWaits`, saving before its render (replay.go:641, 645).
  The record is a key of `board.json`, which is already tracked, so `lymdirs` and `fabriclayout` need no new tracked name.
  `ForeignWaitsFileName` and `ForeignWaitsFile` correctly describe the remaining file as a cache.
- **Failed Rerender.**
  It is retried, and that tick's orch lines are still handled; see prior F2's answer.
  A lost `.lym` also loses an owed render, which then waits for the next board write.
- **Refreshed against metBelow.**
  A task, a beam, an operator step and a plain project read done exactly when that hub's own `Dependencies.met` holds.
  A missing slug reads `gone` unless it was seen done, which differs from `metBelow`'s pruned-as-done on purpose, as the goal asks.
  One divergence remains: a foreign note that is not an operator step reads done once its status is done, while its own board keeps a dependency on it pending until it is promoted or pruned.
  Both sides end at met once the note is pruned, so the gap is transient and below this round's BLOCKING bar.
- **daemon.foreignWaits memory.**
  The memory holds only listed waits whose state is not open.
  So gone, then open, then gone again tells "gone" twice.
  A failed state read or write posts nothing, and each failure logs once per episode.
  A failed post is retried at the next tick.
  The memory is rewritten on every start step, even when no wait is listed.

## Rejected

- README text that differs between machines because of the `(unread)` mark: a new finding below BLOCKING in an incremental round, and the prior fix's allowed split.
- `addedSiblings` (siblings.go) builds `NewDependencies` without the record, so a sibling notice can count a foreign wait already seen done as unmet: a notice-only effect, below BLOCKING, in an unchanged file.
- `boardcli/foreignhub.go`'s `hubPathOf` repeats `creelcli.HubPathOf`: a NIT-level duplication, below BLOCKING.
