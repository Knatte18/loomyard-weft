# Prune a Sketch's raddle store once no entry it names is on the board

The Bolt kept `raddle/<sketch slug>/` for every Sketch a raddle run ever filed, and `lym board prune` never touched it,
so the directory grew with every raddle run while the rest of the Bolt dropped an entry's files once it was done and pruned.

## What changes

- `Board.Prune` removes the raddle store directory of every Sketch whose own entry and every entry it filed are off the board after the prune.
  The store's done marker and its slug guard then have nothing left to guard.
  The removal runs under the board write lock, after `board.json` is saved, and the background sync commits it with the prune.
  A dry run reports the stores it would remove and keeps them.
- `Board.Prune` now returns a `PruneResult` holding the removed slugs and the removed stores' Sketch slugs.
  `lym board prune` prints the stores as `raddle_stores` beside `removed`, and the landing's board prune logs them.
- `lym report raddle` (`reportengine.ComputeRaddle`) still reads the stores at the board tip.
  It now also walks the board branch's first-parent history under `raddle/`.
  For every commit that deleted a Sketch's `store.json`, it reads that store at the commit's first parent,
  so a pruned Sketch still shows in the report with its predicted and actual cost.
- Package docs (`boardengine`, `boardcli`, `reportengine`), the `lym board prune`, `lym board raddle` and `lym report raddle` help, and `docs/overview.md` say the store now leaves with its last entry.

## Design decisions

- A store is removed when none of its slugs, the Sketch's or a filed one, is on the board, whatever took the entry off.
  An entry merged away or removed is as gone as a pruned one.
  So a hub's existing stores whose entries left the board long ago go on the next prune too.
- A `store.json` that cannot be read keeps every store, and the prune still removes the done entries.
  The failure is logged.
  The slug guard already refuses every slug-making write while that file is unreadable and names the `git checkout` that restores it.
- `lym board raddle <slug>` reads only the live store, so it stops answering for a Sketch once the store is removed.
  Its readers ask about live entries: a beam's open project, or draft tasks another raddle run filed.
  Its refusal now points to `lym report raddle` for every Sketch ever stored.
  The decision record named three readers of the store; this is a fourth, and it is left as a live-store lookup rather than taught to read history.
- The report reads a removed store once per deletion commit.
  Now that the slug guard leaves with the store, a later Sketch may reuse a pruned Sketch's slug, and each store then gets its own row.
  Rows stay in Sketch slug order, with the store at the tip first and removed stores newest first.

## Tests

- `TestPruneRemovesARaddleStoreOnceNoEntryItNamesIsLeft` (`internal/boardengine`) covers a store removed once every entry is done, kept while a filed entry or the Sketch entry is open, and reported but kept by a dry run.
- `TestComputeRaddle` (`internal/reportengine`) gains a row for a store a board commit deleted: it is read from history beside a store still at the tip.
- Existing prune tests are updated to read `PruneResult.Removed`.

## Merge danger

**Door:** one-way
**Blast radius:** board
