# Bound `report landed --slug` to the slug's own tags and history

`lym report landed --slug <slug> --extract <dir>` ran at full CPU for minutes and wrote nothing.
The slug's listing went through `ListLanded`, which read the index row and kept records of every archive tag,
and joined each tag with no index row to its landing through `Compute` over the whole parent-branch, board and tag history.

## What changes

- `ListLanded(src, only)` takes the slug to list.
  A non-empty `only` skips every other slug's tag before its index row or kept records are read.
  The `--slug` path of `internal/reportcli/landed.go` passes it.
- For a derived run of that slug, the landing join no longer walks the whole history.
  `earliestLanding` finds the older of the commit that opened the run's pair and the task commit its newest trailer names,
  and the join starts there through `Options.Since`.
  When the history below the tag ends before the pair's opening, the floor is zero and the join reads the whole history, as before.
- Under `Options.joinOnly`, `Compute` reads no run's records past its seed and status.
  It builds no batten index, reads no wakes, stops, settles or rounds, and reads no older board labels.
  The listing needs only which commit landed each run.
  `selectRuns` moves those reads into `RunRow.readSources`, and `LLMSteps` is initialised for every row.
- `walkTagHistory` and `opensPair` factor out the paged first-parent walk that `taskCommitBelow` ran,
  so `earliestLanding` and the join share it.
  A later page now visits only the commits the earlier page did not.
- `doc.go` and the doc comments of `ListLanded`, `Compute`, `readLandings` and `selectRuns` state the bounds and the `joinOnly` exception.

## Design decisions

- The floor is a bound, not a second join.
  It holds for the task commit, a merge naming it, a later squash of its tree, and a time-join window opened by a checkpoint of the run's own pair.
- A listing with no slug is unchanged apart from the `joinOnly` savings, since it still needs the whole history.
- `joinOnly` keeps the kind of no labels for a landing whose slug the board at the walk's start lacks, rather than reading older board commits.

## Tests

`TestListLanded` gains two cases.
One lists a single slug among others and fails when a read touches the other slug's tag commit.
The other joins a derived run's landing with an older landing and an old board commit present,
and fails when any parent-branch or board walk is unbounded.

## To check

- `lym report landed --slug <slug> --extract <dir>` on a real hub's landed slug, such as one with an archive tag in `loomyard-weft`, was not run;
  the tests use fake repositories, so the seconds-scale finish is not measured.
- A slug with an old derived run is still slow.
  The floor is that run's opening, so the join still reads the history from there.
  A listing of one slug costs its span of history, not the whole history, and a slug whose span is long keeps a long walk.
- `earliestLanding` does not reproduce two mis-joins of the unbounded join.
  One maps an older parent-branch commit with the task commit's tree.
  The other maps a checkpoint of an earlier untagged pair of the same slug.
  A listing of one slug can therefore differ from the whole listing in those two cases.

## Merge danger

**Door:** two-way
**Blast radius:** report
