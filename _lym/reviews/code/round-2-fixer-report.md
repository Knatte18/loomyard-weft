---
dispositions:
  - id: F1
    disposition: deferred
    reason: "The origin read of a hub on another machine is not built, following the parent's ruling parent-fbb1a2 (keep it unbuilt). The ruling's premise that the case cannot arise is false: a write judges the named hub on the writing machine (internal/boardcli/foreignhub.go listedHub), and the read runs on the machine whose dobby drives the waiting entry (internal/battencli/foreignwaits.go readHubBoard). Where that machine lacks the hub, the wait shows (unread) and the entry does not start. Closing it needs the parent to accept that limit or to rule the origin read into the task. The change description part of the fix is done."
---

## What changed

Only `_lym/landing/summary.md`, so there is no commit, and no code or test changed.
No gate ran and no test was red-checked.
`lym loom validate-description` passed after the last edit.

- The `.lym`-cache statements now say that `board.json` holds handle and state under `foreign_waits`, and that `.lym/foreign-waits.json` holds only the unread marks and the owed render.
- The design decision on reading only this machine's hubs no longer claims the other-machine case cannot arise.
  It states what happens when it does.
  The mention of the dropped follow-up note is removed.
- The `legacybeam.go` split is listed with the other moves made for the line-count ratchet.

## Self-check

- fix-code-correctness: no findings.
  It remarked outside its lens that one line was over 120 characters; that line is now split.
- fix-code-consistency: LOW, "until a machine that has the hub records the awaited entry as done" reads as if one eventually will; fixed, the text now says the wait can last indefinitely and why.
- fix-proposal: no findings.

## Disputed

## Deferred

- F1, the origin read (parts 1 and 2 of its `fix` key): see `Rulings`.
  The parent must either accept that a waiting entry can stay `(unread)` on a machine without the named hub, or rule the origin read into the task.

## Rulings

- F1 (carries F3), ruling parent-fbb1a2: it asks to keep the other-machine origin read unbuilt, because the case cannot arise.
  The read is left unbuilt and no code changed.
  The stated premise is false, on the evidence in the F1 disposition.
  I told the parent once (creel message 7799), including that round 1 had also marked F3 in scope.
