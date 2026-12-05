---
round: 1
focus:
  - "internal/reportengine/landings.go `joinTime`, `windowCommit`, `mayClaim`: does a one-slug listing give each listed run the same landing as a listing of every slug, including the two mis-join cases the `c5686f971` commit message names? Check `mayClaim` against the old per-owner loop (first unclaimed commit in the chain at or after the opening and not after the close), notably a chain that is not time-sorted, equal commit times, and a commit a window skips because it lies past the close."
  - "internal/reportengine/boardhistory.go `doneAfter` and `readNext`: does the incremental read return the same close as the old whole-history lookup? Check a done span that starts before the opening and continues, a slug that is never done after the opening, a read error mid-way, and a call made after `readRest` or `readOlderLabels`."
  - "internal/reportengine/landings.go `readLandings` and `assemble`: with `joinOnly` unset, does the report read every listed commit before `labelsAt`, `readOlderLabels` and the freshness checks, so its output is unchanged? With `joinOnly`, is no kind or `no board commit holds an entry` finding lost that a caller still reads?"
  - "The `--extract` path (`ExtractLanded`, `ListLanded` in internal/reportengine/landed.go): does the diff make both `--slug` and `--extract` finish in seconds for older derived slugs as the decision record's Goal asks, and does the commit message's figure claim carry a sign its command reached the changed path?"
  - "internal/reportengine/landed_test.go: does the new test pin the one-slug versus all-slug agreement and the bounded board read with independent expected values, and does it duplicate an existing test's coverage?"
  - "Doc comments in internal/reportengine/doc.go, report.go, landed.go and landings.go: do they match the changed behavior, with no stale `readBoardHistory` reference left anywhere in the repository?"
---

Seed focus for round 1 against the Goal in the decision record: bound the time join's board read while keeping the one-slug listing in agreement with the whole listing.
