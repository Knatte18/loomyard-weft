---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposal alone records a project landed by its members as done for ever, although a member filed later reopens it on its own hub. A project with no done status and a landing member not done now reads open again."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "One write per posted line does not stop the repeats while every write fails. The memory is also written before any post, and a failed write posts nothing."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

## What changed

- **F1.** The handle and state of each waited-on entry are stored in `board.json` under the new top-level key `foreign_waits`, the finding's second way.
  `.lym/foreign-waits.json` keeps only the unread marks and the owed render, and `read_at` is gone, since nothing read it.
  `Board.RefreshForeignWaits` writes the record inside the board's write section, and `replayforeign.go` merges it on a replayed push.
  The unverified fact holds: `commitDirty` commits every changed file of the Bolt checkout (`internal/boardengine/sync.go`), so `board.json` is carried.
- **F2.** The refresh keeps a render-owed count in the cache until the board files are written.
- **F4.** `ForeignRecord.Refreshed` counts a plain project done when its landing members are, and reopens it while one is not done.
  A project whose landed members were pruned stays done.
- **F5.** `Config.ForeignEntries`, wired in `lym board`, seeds the record in the write that adds the dependency.
- **F6, F7.** `daemon.foreignWaits` forgets an open wait, writes its memory before any post and after each one, and warns once per episode.
- **F8, F9, F10, F11.** Doc corrections at the named sites.
- **File length.** The legacy beam-settings code moved from `store.go` to `legacybeam.go`, and that file's ratchet entry is lowered.

The last gate run over each changed package passed.

Red-checked, each failing with its code broken and passing restored:

- `TestForeignWaitsOnTheBoard`: without the seed call, the seeded name was missing;
  without the owed-render condition, the next refresh wrote no overview;
  without `ForeignWaits` in `Store.Save`, the wait never ended;
  with the caller's selector ignored, a refresh naming no wait changed the waiter.
- `TestForeignRecordRefreshed`: without the project rule, `ten:project` read open;
  without the reopen rule, `ten:growing` read done;
  without its member guard, `ten:emptied` read open.
- `TestFabricReplay`: without the merge call, the record stayed origin's;
  without the reopen exception, `ten:reopened` stayed done.
- `TestForeignWaits`: without the open-wait filter, the second removal posted no line;
  returning on every read error, the listed waits posted no line.

Not covered by a test: the write-before-post gate of F7, the owed-render count between two processes,
and the battencli selection of the driven waits.

## Self-check

All lenses returned a report.

- fix-code-correctness 1, LOW, owed render cleared outside the lock: fixed.
  The mark is a count, and only the refresh that raised it last clears it.
- fix-code-correctness 2, LOW, `open`, `gone` and handle flip between machines: fixed, with fix-proposal 2.
- fix-code-consistency 1, LOW, `list` help: fixed.
- fix-code-consistency 2, LOW, `WaitingTask.Dependencies` and `Pending` docs: fixed.
- fix-code-consistency 3, LOW, `DobbyTasks` comment: fixed.
- fix-code-consistency 4, LOW, boardengine's package doc on `board.json` keys and the replay: fixed.
- fix-proposal 1, BLOCKING, a members-landed project stays done: fixed-differently.
  A project whose members were all pruned stays done, where the proposed rule would reopen it.
- fix-proposal 2, MEDIUM, non-done states flip between machines: fixed.
  Each dobby refreshes only the waits of the entries it drives.
  Entries driven on two machines that wait on the same dependency can still flip it when the machines' clones of the other hub differ.
- fix-proposal 3, LOW, a render problem blocks the facts and the lines: fixed for a render that fails after the save,
  whose waits now still post their lines.
  A board `checkRenders` refuses takes no write at all, the refresh included, and that stays.

## Disputed

None.

## Deferred

None.

## Rulings

None.
