# Prune a Sketch's raddle store once no entry it names is on the board

`raddle/<sketch slug>/` on the Bolt kept every Sketch a raddle run ever filed, since `lym board prune` never touched it,
so the directory grew with every raddle run while the rest of the Bolt drops an entry's files once it is done and pruned.
`Board.Prune` now removes a Sketch's store directory once the board holds neither the Sketch's entry nor any entry it filed.
At that point the store's `store.json` done marker and its slug guard have nothing left to guard.
`lym report raddle` reads a removed store from the board branch's history, so a pruned Sketch still shows in the report.

## Prune

- `Board.Prune` returns a `PruneResult` with `Removed`, the pruned entry slugs, and `RaddleStores`, the Sketch slug of each store it removed.
  Callers in `boardcli`, `cleanupcli` and `battencli` are updated.
- `RaddleStore.offBoard` picks the stores to remove: those whose Sketch slug and every filed slug are absent from the board after the entries are pruned.
  A dry run reports the stores it would remove and removes nothing.
- The directories are removed after `board.json` is saved.
  A directory that cannot be removed is logged with its path and left out of `RaddleStores`, and the prune goes on,
  so the decision records, the render and the sync of the pruned entries still run.
  A raddle store that cannot be read is logged and kept whole, and the entries still prune.
- `lym board prune` and the `board` segment of `lym cleanup` print the removed stores as `raddle_stores`.
  The help texts of `lym board prune`, `lym board raddle` and `lym cleanup`, the package docs and `docs/overview.md` state the removal rule.

The trigger is wider than "every entry it filed is done and pruned": a store goes once no slug it names is on the board, whatever took the entries off.
Narrowing it to done-and-pruned entries would need a record of slug renames, which the board does not keep.

## Raddle report

`ComputeRaddle` lists the stores at the board tip,
then walks the first-parent history of `raddle/` and reads each store whose `store.json` a commit deleted at that commit's first parent.
A Sketch whose slug a later store reused shows once per store; rows are in Sketch slug order, the tip store first and then removed stores newest first.

A part slug can now be filed by more than one store over time, so each store counts only its own runs of a part.
A store's filing time is the committer time of the first-parent board commit that added its `store.json`; a rewrite of the file does not move it.
A store counts the part's archive tags committed from its filing time up to the next store's filing time for that part.
A run that lands after the prune that removed its store still counts for that store.
The Sketch's `created` stamp is not used, since a Sketch can sit on the board long before it is raddled.

## To check by hand

- The reused-part-slug bound in `internal/reportengine/raddle.go#runsOfStore` assumes every archive tag of a part is committed after the board commit that filed the part's store.
  `FileRaddle` files parts as drafts, so a part needs a release before it runs,
  but how the board sync batches the store write into a commit is untraced, and clock skew between machines can put a tag near a boundary into the wrong row.
  Confirm each store of a reused part slug counts only its own runs on a real board.
- A prune and a new filing of the same Sketch slug in one board commit hide the old store from the report, since no commit then deletes its `store.json`.
- A replayed push of the commit that filed a store can move its filing time later.
- Check that `offBoard`'s wider trigger, a store removed once no slug it names is on the board for any reason, is the rule wanted in `internal/boardengine/raddlestore.go#offBoard`.

## Merge danger

**Door:** one-way
**Blast radius:** board
