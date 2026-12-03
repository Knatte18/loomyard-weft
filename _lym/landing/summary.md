# hubreconcile: rename legacy account values to letters in the walk

An older build's `default` and account numbers from 1 to 26 still load, but stay stored in their old form.
`hubreconcile`'s walk now rewrites them to what they read as, on every walk and with no marker:
`default` becomes `auto`, and a number becomes the letter at that position (1 is `A`).
A number above 26 has no letter: it is refused wherever it is used, and the walk leaves it as it is.

The rename covers:

- `beam.account` and `beam.task_account` in each walked worktree's own `beam.yaml`,
  committed with that worktree's reconcile;
- the `account` field of every board entry, with or without `run_settings`,
  in the same board write as the `run_settings` carry.

No machine file is read or written for the rename.
The reconcile notice mailed to the orch names the renamed values.

## Design decisions

- On a hub that sets `claude.account_letters`, the hub-wide step first adds each letter the renames will write
  and the list lacks to the board's `claude.yaml`, and commits it before any rename to that letter.
  A hub with no list is left without one.
- A number is held, and keeps loading as before, while the list lacks its letter.
  Every number is also held while the board's `claude.yaml` has any uncommitted change,
  since the list on disk may differ from the one other machines read.
  Holding a number does not hold `default`, which is still renamed to `auto`.
  A held number leaves the build stamp stale, so a later walk retries it.
- A skipped hub-wide step leaves every board entry untouched, `default` included.
  Walked worktrees' `beam.yaml` files are still renamed, except for held numbers.
- A `claude.account_letters` value that is not a list of text is refused, naming the file and the command that sets it.
- `boardengine.RewriteRunSettings` is now `RewriteEntrySettings`:
  it hands the callback an `EntrySettings` holding both `run_settings` and `account`,
  and visits every entry that holds either.
- `fabricengine.Bolt` gains `FileUncommitted`, which backs the uncommitted-list check.
- `PATTERN-config-layers` and the `hubreconcile` and `dobbyengine` package docs describe the rename.

## Merge danger

**Door:** one-way
**Blast radius:** hub

The walk rewrites stored values in `board.json`, worktree `beam.yaml` files and possibly the hub's letter list,
and reverting this commit does not restore them.
An older build on another machine refuses a lettered account until it is updated.
