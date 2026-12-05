# Read the board only as far as a one-slug landed listing needs

`report landed --slug <slug>`, and its `--extract`, took tens of seconds for older derived slugs.
Nearly all of that time went to the landing join, which parsed the 78 KB board file at every board commit from the slug's floor to the board tip:
about 8,100 commits for `agent-builds-trimpath` and 23,000 for `drift-child-error-in-halt`.

## What changes

- The board history is listed up front and read lazily: oldest first, each commit once, only as far as a question needs (`internal/reportengine/boardhistory.go`).
  `doneAfter` reads on only until the first commit after the window's opening at which the slug reads done.
  `readRest` reads what is left, and a report that needs landing kinds calls it, so its reads are unchanged.
- `joinTime` asks the board for a window's close only once that window holds an unclaimed parent-branch commit, through `windowCommit`.
- Under `Options.joinOnly`, which only the landed listing uses, no landing takes labels.
  The listing reads only which commit landed each run, so it no longer needs the rest of the board for kinds.
- A one-slug listing sets the new `Options.joinSlug`.
  The time join then maps the listed slug's windows first.
  It maps another slug's window only when `mayClaim` says that window can claim one of those commits, whatever close the board gives it.
  `mayClaim` reads no board.
  A window cannot claim a target before its opening.
  It also cannot claim one past an earlier unclaimed commit that is no newer than the target, since any close reaching the target reaches that commit first.
  So a clash on the listed slug's landing is still found, and its landings match the listing of every slug.
- `doc.go` and the doc comments of `ListLanded`, `Options`, `readLandings`, `joinTime` and `assemble` state the lazy read and the `joinSlug` rule.

## Design decisions

- The extract path keeps the landing join.
  Skipping it would have dropped the landing commit and time from the extract's output line for a derived run.
  The lazy read already brings that path down to seconds.
- `mayClaim` is exact: it assumes no order of commit times along the first-parent chain.
  The listing of every slug (`joinSlug` empty) maps every window as before.
- Under `joinSlug`, other slugs' landings may be left unmapped in the computed report.
  `ListLanded` reads only the listed slug's derived runs from it.

## Measurements

One-slug listings, run on the real hub with the installed binary and then with a build of this change, back to back:

| Slug | Before | After | Output |
|---|---|---|---|
| `agent-builds-trimpath` | 23.9 s | 3.0 s | identical |
| `drift-child-error-in-halt` | 68.8 s | 6.2 s | identical |

The machine had a load average near 30 on 12 cores, so the absolute times are inflated.
An earlier pair on the same machine gave 18.0 s before and 1.7 s after for `agent-builds-trimpath`.

The new build's full listing matched the installed binary's run for run, apart from one tag that landed between the two runs.
For 37 derived slugs, one in 25 of all derived slugs in name order, the one-slug listing matched that slug's lines in the full listing.
Their one-slug times ran from 2.0 s to 11.1 s under the same load.

## Tests

`TestListLanded` gains one case.
A time-joined derived run of the listed slug maps its landing, and another slug's window opens earlier and closes at a much later board commit.
The case fails when the listing reads that later board commit, as the eager read before this change did.

## To check

- What remains is the listed slug's own time-join window and the exact join of every archive tag from the floor on.
  The board read costs a few milliseconds per commit, so a slug whose board entry was marked done long after its window opened still reads that whole stretch.
- The full listing, with no slug, still reads the whole history; its time was not compared under equal load.

## Merge danger

**Door:** two-way
**Blast radius:** report
