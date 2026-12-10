---
verdict: APPROVED
findings:
  - id: F1
    carries: F1
    severity: MEDIUM
    class: design
    location: internal/reportengine/raddle.go#runsOfStore
    summary: "runsOfStore bounds a store's runs by RaddleStoreEntry.Created, which is the Sketch entry's created stamp (raddlefile.go sets it from RaddleFiling.Created, the Sketch's stamp), not the time the store was filed; a later Sketch created before an earlier store's part landed, or before the earlier Sketch itself, moves that run into the wrong row, so ActualUSD and Unlanded still mix two stores' runs of a reused part slug"
    fix: "In internal/reportengine/raddle.go, bound each store's runs by the committer time of the first-parent board commit that added its store.json instead of entry.Created. Give storedSketch a field `filed time.Time`. In listStoredSketches, the existing Log walk (FirstParent, PathPrefix raddle) already visits, newest first, every commit whose Paths hold a Sketch's store.json; keep per Sketch the store last listed without a filed time (its store at the tip first, then each removed store as its deleting commit is met), and when a commit holds the store.json at commit.SHA (raddleFileAt found) but not at commit.Parents[0], set that pending store's filed to commit.Committed and clear the pending mark. A commit whose first parent also holds the file is a rewrite and sets nothing; a store added in a root commit keeps a zero filed time. Build the per-part stamp map from record.store.filed in place of entry.Created, call runsOfStore(tagsBySlug[part], record.store.filed, filedByPart[part]), keep its rule that a zero time is earlier than every other, and reword the ComputeRaddle and runsOfStore doc comments from created stamp to the commit that filed the store. In internal/reportengine/raddle_test.go, give storeSketchCreated the store commit's hour as a parameter (it commits every store at at(50) today), and change the row EachStoreOfAReusedPartSlugCountsOnlyItsOwnRuns so that iota is created at(10) and committed at hour 12, p1 lands at hour 30 with cost 1, the prune commit is at hour 60, kappa is created at(5) and committed at hour 70, and p1 lands at hour 80 with cost 6; want iota ActualUSD figure(1) and kappa ActualUSD figure(6), both with Unlanded empty. Today's code gives iota 7 and lists p1 unlanded for kappa. Keep a run landed after the prune, as the hour-65 run is today, in iota's row. Unverified: that every archive tag of a part is committed after the board commit that filed the part; I did not trace where the archive tag's commit is made against the board sync, and clock skew between machines can put a tag near a boundary in the wrong row."
  - id: F2
    carries: F4
    severity: LOW
    class: decision
    location: internal/boardengine/raddlestore.go#offBoard
    summary: offBoard removes a store once no slug it names is on the board whatever took the entries off, while the goal asks for removal once every filed entry and the run's own entry is done and pruned; the arbiter's ruling arbiter-r1-cf7159 keeps the wider trigger, but no Added after Discussion entry records it
    fix: "Choose one. (a) Accept the wider trigger: the code stays as the arbiter's ruling arbiter-r1-cf7159 in the decision record's Rulings section says, and the fixer has no work. (b) Narrow it: offBoard also keeps a store while any board entry carries a slug the store's Filed list held before a rename, which needs a record of renames the board does not keep today; without such a record, (a) is the only change that holds."
prior:
  - id: F1
    status: open
    answer: "The rebuttal holds against the proposed upper bound: a part's own landing runs Board.Prune, so its tag can be committed after the commit that removed its store, and I accept that. The bound it chose instead is also wrong. RaddleStoreEntry.Created is the Sketch entry's created stamp, not the store's filing time, and a Sketch can be created long before it is raddled. Carried as F1 with a bound taken from the commit that added the store's store.json."
  - id: F2
    status: resolved
    answer: "Board.Prune(false) fills RaddleStores from offBoard and returns noWrite before afterSave runs, so the cleanup dry run lists the stores --apply removes; segments.go returns raddle_stores and the cli.go board line names them."
  - id: F3
    status: resolved
    answer: "afterSave now logs each failed RemoveAll with the Sketch and the path, leaves that Sketch out of RaddleStores and returns nil, so followDecisionRecords, the render and spawnSync still run."
  - id: F4
    status: open
    answer: "Held by the parent. The arbiter ruling arbiter-r1-cf7159 keeps the wider trigger, but the prior-findings section lists no Added after Discussion entry, and a held finding is resolved only by quoting one. Carried as F2."
  - id: F5
    status: resolved
    answer: "boardcli/doc.go, boardengine/doc.go, the lym board prune help and the lym board raddle help all state that a store goes once neither the Sketch nor any entry it filed is on the board, which is the rule offBoard applies."
---

### [MEDIUM] A store's runs are bounded by the Sketch's created stamp, not by when the store was filed

**Location:** `internal/reportengine/raddle.go#runsOfStore`

**Issue:** `runsOfStore` keeps a part's tags committed from `entry.Created` up to the next `Created` among the stores that filed the part.
`RaddleStoreEntry.Created` is written by `FileRaddle` from `RaddleFiling.Created` (`internal/boardengine/raddlefile.go:61-63`, `:254`): the Sketch entry's created stamp, which `stampDates` sets when the note is first made.
A Sketch can sit on the board for a long time before its raddle run files anything, so this stamp says nothing about when the store began to own a part slug.
Suppose Sketch `kappa` was created on day 1, Sketch `iota` was created and filed `p1` on day 2, `p1` landed on day 5, and the prune removed iota's store on day 6.
If kappa is then raddled on day 10 and files `p1` again, kappa's stamp (day 1) is earlier than iota's (day 2), so `runsOfStore` treats kappa as the older store.
Kappa counts nothing and lists `p1` as unlanded.
Iota, with no later stamp, counts both its own run and kappa's.
If kappa was created between iota's creation and iota's run, iota's run moves to kappa instead.
The round-2 test row uses created stamps in the same order as the filings, so it cannot catch this.
The focus question for this round, whether each store counts only its own runs, is therefore answered no.

### [LOW] The wider removal trigger is ruled but not recorded as an added entry

**Location:** `internal/boardengine/raddlestore.go#offBoard`

**Issue:** `offBoard` removes a store once neither the Sketch slug nor any filed slug is on the board, whatever took the entries off.
The arbiter's ruling `arbiter-r1-cf7159` keeps that trigger.
The prior-findings rules resolve a held finding only by quoting an `Added after Discussion` entry, and the list names none, so the finding is carried for the parent to close.

## Focus verdicts

Each directive was reached and judged; none was departed from.
- Raddle row bounds: the row for the store at the tip has no upper bound unless a later stamp exists.
  A zero-stamp store counts every tag before the first stamped store of the part, and a legacy zero-stamp store cannot share a part with a stamped one, since its slug guard held the part until it was removed.
  The defect is the source of the stamp (F1).
- Cleanup dry run: lists `raddle_stores` (prior F2 resolved).
- Prune afterSave: completes and logs (prior F3 resolved).
- Removal rule in the docs: consistent (prior F5 resolved).
