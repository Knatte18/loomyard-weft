---
round: 2
ledger:
  - key: foreign-record-done-fact-only-in-lym-cache
    rounds: [1]
    status: resolved
  - key: failed-rerender-after-refresh-never-retried
    rounds: [1]
    status: resolved
  - key: other-machine-hub-origin-read-not-built
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: foreign-plain-project-all-members-landed-stays-open
    rounds: [1]
    status: resolved
  - key: foreign-entry-shown-by-slug-before-first-read
    rounds: [1]
    status: resolved
  - key: gone-told-memory-not-cleared-on-reopen
    rounds: [1]
    status: resolved
  - key: told-memory-write-failure-repeats-line-and-warnings
    rounds: [1]
    status: resolved
  - key: boardcli-doc-after-cell-says-slugs
    rounds: [1]
    status: resolved
  - key: boardengine-doc-contradicts-user-note-and-foreign-rules
    rounds: [1]
    status: resolved
  - key: overview-note-section-order-stale
    rounds: [1]
    status: resolved
  - key: pending-dependencies-field-doc-slugs-only
    rounds: [1]
    status: resolved
---
Round 1 raised 11 findings: 1 BLOCKING, 3 MEDIUM, 6 LOW, 1 NIT.
Round 2 found ten of them resolved.
The handle and state of another hub's entry now live in `board.json` under `foreign_waits`; only the unread marks and the owed render stay in `.lym/foreign-waits.json`.

One key stays open: the read of a hub on another machine from its Bolt repository's origin, which the goal names and `readHubBoard` does not do.
The parent has since ruled it in scope, so it is no longer an open choice and is now classed `design`.
The same finding reports that the change description still calls the record a machine-local `.lym` cache.
