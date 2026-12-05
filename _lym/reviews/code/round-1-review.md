---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/reportengine/landed_test.go:149
    summary: No test pins that a one-slug listing still finds a time-join clash from another slug's window, the mayClaim-true branch and second claim loop of joinTime under joinSlug.
    fix: "Add one row to the TestListLanded table after the row ending at landed_test.go:149, with slug \"derived\". Setup: w.boardCommit(\"bd1\", 1, boardTask(\"derived\", \"\", \"feature\"), boardTask(\"other\", \"\", \"feature\")); w.pairOpening(\"open-d\", 20, \"derived\"); w.pairOpening(\"open-o\", 30, \"other\"); w.checkpoint(\"cp-d\", 40, \"derived\"); w.checkpoint(\"cp-o\", 45, \"other\"); w.parentCommit(\"L1\", 50, \"one landing both windows reach\"); w.boardCommit(\"bd2\", 60, boardTask(\"derived\", \"done\", \"feature\"), boardTask(\"other\", \"done\", \"feature\")); then tag both with the done status as the previous row does: w.tagOver(\"derived\", \"td\", \"cp-d\", at(100), seedText(\"darn\"), status, nil) and w.tagOver(\"other\", \"to\", \"cp-o\", at(190), seedText(\"darn\"), status, nil). Want []wantListed{{tag: tagName(\"derived\", \"td\"), derived: true, reasonPrefix: \"no landing commit joins the tag\"}}, no commit, which is what the listing of every slug gives since both windows claim L1. Name it for the behaviour, such as \"a time-joined run of the listed slug stays unmapped when another slug's window also claims its landing\". Unverified: the row was not run, so confirm it passes now and fails when mayClaim is made to return false."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/reportengine/landed.go:67
    summary: The new doc text says each run of a one-slug listing gets the landing a listing of every slug gives it, but the bounded parent walk still lets it differ, in the two mis-joins earliestLanding documents and when another slug's window opened before the walk's start.
    fix: "Narrow the agreement claim to what the board bound guarantees: the board read changes no landing a one-slug report over the same parent walk would map. In landed.go:67-68 replace \"so each run's landing matches the one a listing of every slug gives it\" with \"and that bound changes no landing the join maps over the slug's span\". In doc.go, replace the line \"The slug's landings still match those of a listing of every slug.\" with \"Bounding the board read changes none of the slug's landings over that span.\" In _lym/landing/summary.md, in the joinSlug bullet of What changes, replace \"and its landings match the listing of every slug\" with \"so the board bound changes none of its landings over the slug's span\", and add a To check bullet: a one-slug listing can still differ from the whole listing where the parent walk's floor cuts off another slug's earlier landing, a case that predates this change."
  - id: F3
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/reportengine/report.go:22
    summary: The Options.joinOnly doc says every landing keeps the kind of no labels, but an unmapped landing keeps the kind unmapped; only a mapped landing takes the kind of no labels.
    fix: "In report.go:22 change \"Every landing keeps the kind of no labels,\" to \"Every mapped landing keeps the kind of no labels,\"."
---

### [MEDIUM] No test pins the clash branch of the one-slug time join

**Location:** `internal/reportengine/landed_test.go:149`

**Issue:** The only `joinSlug` row places the other slug's unclaimed `O1` before `L1`, so it covers only `mayClaim` returning false.
If `mayClaim` always returned false, or the second claim loop in `joinTime` (`landings.go:467-480`) were dropped, every test would still pass,
while a one-slug listing would map a landing the full listing leaves unmapped.
That agreement is what the Goal asks the bound to keep.
I traced the proposed row by hand: `td`'s and `to`'s walks stop at their own pair openings, so neither is exact-joined;
both windows open before `L1` (40 and 45), no earlier unclaimed commit lies in either, and both close at `bd2`, so both claim `L1` in the full listing and `mayClaim(other, L1)` is true under `joinSlug`.

### [LOW] The doc claims full agreement with the listing of every slug

**Location:** `internal/reportengine/landed.go:67`

**Issue:** `landed.go:67-68` and `doc.go` ("The slug's landings still match those of a listing of every slug") claim agreement without exception,
while `earliestLanding`'s own doc names two mis-joins its floor does not reproduce.
The correctness lens also traced a third: another slug whose pair opened before the parent walk's start keeps its earlier checkpoint through `checkpointFloor`,
its own landing is cut off from the chain, and its window then claims the listed slug's landing, leaving the listed run unmapped where the full listing maps it.
That divergence predates this diff; the defect is the new text promising agreement the code does not give.
The change description repeats the claim.

### [NIT] `Options.joinOnly` doc overstates which landings keep the kind of no labels

**Location:** `internal/reportengine/report.go:22`

**Issue:** `assemble` sets `LandingKindUnmapped` for a landing no join maps (`landings.go:565`) and `kindOfLabels(nil)` only for a mapped one (`landings.go:571`).
The `assemble` doc at `landings.go:559` already says it correctly.

## Rejected

- None of the lens findings were rejected. The scope lens reported no finding: every change traces to the Goal's bounded-board-read candidate or is forced by it, and taking that candidate over skipping the join on `--extract` is the Goal's own choice of alternatives.

## Focus notes

- `joinTime`, `windowCommit`, `mayClaim`: `windowCommit` picks the same commit as the old per-owner loop, including an unsorted chain, equal times and a commit past the close, since time claims never block one another. `mayClaim` is a necessary condition of that pick, so every window that claims a listed-slug commit is still mapped. The two `c5686f971` mis-joins come from `earliestLanding`'s floor, which this diff leaves unchanged.
- `doneAfter`, `readNext`: same close as the whole-history lookup for a done span starting before the opening, a slug never done, and a call after `readRest` or `readOlderLabels`. A read error leaves the commit unread and propagates.
- `readLandings`, `assemble`: without `joinOnly`, `readRest` runs before `slugsLackingLabels`, `readOlderLabels`, `labelsAt` and freshness, so the output is unchanged. Under `joinOnly`, the dropped kind and finding have no reader in `ListLanded`.
- `--extract`: `reportcli/landed.go:129` runs `ListLanded` before `ExtractLanded` at `:151`, so the lazy read serves both. The change description's figures are listing timings, and the new `TestListLanded` row pins that the one-slug path is the lazy one.
- The new test uses literal expected values and adds a row rather than a test; its gap is F1.
- No `readBoardHistory` reference is left outside the run records.
