# Prune a Sketch raddle store from Bolt once every entry it filed is done

`raddle-store-prune` · Task · enhancement, board, report · starting · Worktree-Create

## What was seen

Bolt keeps `raddle/<sketch slug>/` for every Sketch a raddle run ever filed:
`proposal.yaml`, `cold-proposal.yaml`, `decision-record.md` and `store.json`.
`lym board prune` never touches it (`internal/boardengine/doc.go`, "Raddle store"), so the directory grows with every raddle run,
while the rest of Bolt drops an entry's files once it is done and pruned.

The store serves three readers:
- `FileRaddle` reads `store.json` as the filing's done marker, so a filing runs once.
- The board's write critical section refuses a new entry under a slug the store holds.
- `lym report raddle` compares each Sketch's predicted cost with what its filed parts cost.

## Idea

`lym board prune` removes a Sketch's store once every entry it filed, and the raddle run's own entry, is done and pruned.
The done marker and the slug guard then have nothing left to guard.
`lym report raddle` reads a removed store from Bolt's git history, which it already reads, with the archive tags,
so a pruned Sketch still shows in the report.
