# Bound the landed listing of one slug to that slug's tags and span

`report landed --slug <slug>`, with or without `--extract`, used to read every archive tag of the records repository.
Whenever any tag in the repository was a derived run, it also ran the landing join over the whole history of the parent branch, the board and the records branch.
On a records repository of 1764 archive tags, 908 of them derived, that took over two minutes at full CPU before the extract began, so `--extract` looked hung and wrote nothing.

## What changed

- `ListLanded` takes the slug to list, empty for every slug.
  A listing of one slug reads only that slug's tags.
  An indexed run, which is every run landed since index rows exist, needs no join at all.
- When the slug has derived runs, the landing join opens at the earliest commit it can map to one of them.
  The time join maps only commits after the opening of the run's pair.
  The exact join maps the task commit named by the newest trailer above that opening, or a later commit holding it.
  So the window opens at the older of the pair's opening and that task commit.
  When the history below a tag ends before its pair's opening, the join still reads the whole history.
- A join-only report, which the listing alone uses, reads no run's batten, wake, stop, settle or round records and no board labels from before its walk.
  The listing reads only which commit landed each run, so none of them changed its output.
- The paged walk down a tag's history is now one function, `walkTagHistory`, shared by the exact join and the new window bound.

## Figures

Measured on the same records repository, before and after this change:

| Call | Before | After |
|---|---|---|
| `--slug landlock-trial-binaries` (indexed) | 154.5 s | 0.22 s |
| `--slug landlock-trial-binaries --extract <dir>` | over 120 s, stopped | 0.31 s, 24 files written |
| `--slug agent-builds-trimpath` (derived, 2026-11-29) | not timed; ran the same whole-history join | 12.2 s |
| `--slug drift-child-error-in-halt` (derived, 2026-11-03) | not timed; ran the same whole-history join | 41.6 s |
| listing of every slug | 133.3 s | 83.2 s |

The four derived slugs checked (`agent-builds-trimpath`, `drift-child-error-in-halt`, `codex-astra-fan-bench`, `plan-ahead-rename-old-side`) list the same landing commit, or the same reason for none, as the listing of every slug.
The listing of every slug is identical to its output before the change, line for line, apart from the two runs archived between the two captures.

## Design decisions

- The derived-run window keeps every tag in it, not only the slug's.
  A clash, where two tags claim one landing commit, then leaves both unmapped exactly as in the listing of every slug.
- An older derived slug still costs tens of seconds: almost all of it is parsing each board commit in the slug's span for the time join.
  Bounding that would change which runs the time join weighs against each other, so the listing of one slug could disagree with the listing of every slug.
  This change leaves it.

## Tests

`TestListLanded` gains two rows.
One lists one slug and checks that no file of another slug's tag is read.
The other lists a slug whose derived run lands after its pair's opening, and checks that it joins its landing commit with every walk of the parent branch and the board bounded by a start time or a page limit.

## Merge danger

**Door:** two-way
**Blast radius:** report
