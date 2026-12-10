---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/reportengine/raddle.go#raddleRow
    summary: once a store is removed its slugs can be reused, and each store's row then sums every archive tag of a reused part slug, so actual cost and the unlanded list mix two stores' runs
    fix: "In internal/reportengine/raddle.go, give storedSketch a removedAt time.Time, set in listStoredSketches from the deleting commit's LogCommit.Committed (zero for a store at the tip). In raddleRow, before summing `tagsBySlug[part]`, keep only tags whose TagRef.Committed is not before entry.Created (when Created is non-zero) and, when store.removedAt is non-zero, not after store.removedAt; a part left with no tag goes to Unlanded as today. Add a row to TestComputeRaddle where a removed store and a store at the tip file the same part slug, each with its own landed tag, and assert each row's ActualUSD from literals. Unverified: that every archive tag of a store's own part is committed after that store's Created stamp; stores written before Created was recorded have a zero Created and get no lower bound."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/cleanupcli/segments.go:95
    summary: the lym cleanup board segment now deletes raddle stores through Board.Prune but lists only removed, so its dry run hides deletions --apply makes, against cleanupcli/doc.go's promise to list what --apply would remove
    fix: "In internal/cleanupcli/segments.go, the board segment returns `map[string]any{\"removed\": removed, \"raddle_stores\": pruned.RaddleStores}`. In internal/cleanupcli/cli.go, the board segment help line reads `board       done board entries and the raddle stores they leave unused (lym board prune)`."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/board.go#Prune
    summary: a RemoveAll failure in Prune's afterSave returns an error after board.json is saved, so the decision-record step, the render and the sync are skipped and the caller gets an empty PruneResult although entries were pruned
    fix: "In Board.Prune's afterSave closure, try every store: on a RemoveAll error log it with logger.Warn naming the Sketch and drop that Sketch from result.RaddleStores, then go on; return nil so the decision records, render and sync of the entry prune still run. A store left half-removed without its store.json is then out of ReadRaddleStore's view; name it in the warning so the operator can remove it by hand."
  - id: F4
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/boardengine/raddlestore.go#offBoard
    summary: offBoard removes a store once no slug it names is on the board whatever took the entries off, while the goal asks for removal once every filed entry and the run's own entry is done and pruned; a filed part renamed or removed while open no longer keeps the store
    fix: "Choose one. (a) Accept the wider trigger: the run's parent records it as an Added after Discussion entry, and the code stays. (b) Narrow it: offBoard also keeps a store while any board entry carries a slug the store's Filed list held before a rename, which needs a record of renames the board does not keep today; without such a record, (a) is the only change that holds."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardcli/doc.go:84
    summary: the doc says prune removes the store with the last entry the Sketch filed, but the store also waits for the Sketch's own entry, and the diff's other docs state that rule
    fix: "Replace the line with `// Prune removes the store once neither the Sketch nor any entry it filed is on the board.`"
---

The diff makes both changes the goal asks for.
`Board.Prune` removes a spent store under the write lock, and the pusher's stage-all commit carries the deletion even when no entry changed and no event is recorded.
`lym report raddle` reads removed stores from the board branch's first-parent history.
No finding blocks.

### [MEDIUM] A reused slug mixes two stores' runs in the raddle report

**Location:** `internal/reportengine/raddle.go#raddleRow`

**Issue:** Before this diff the slug guard kept every slug a store named, so no later entry could reuse a filed part's slug.
Now the guard leaves with the store, and the new `ComputeRaddle` doc promises one row per store for a reused slug.
`raddleRow` still sums every archive tag in `tagsBySlug[part]` (`raddle.go:187`), so the older store's row counts the newer run's cost.
A part the newer store has not landed also shows as landed.

### [MEDIUM] The cleanup board segment hides the stores it deletes

**Location:** `internal/cleanupcli/segments.go:95`

**Issue:** `lym cleanup` calls `board.Prune(apply)`, which now deletes raddle store directories, but it prints only `removed`.
`cleanupcli/doc.go:7` says the dry run lists per segment what `--apply` would remove.
The help line in `cleanupcli/cli.go` still reads "done board entries".
`lym board prune` and the landing's log both surface `raddle_stores`.

### [LOW] A failed store removal leaves the prune half-applied

**Location:** `internal/boardengine/board.go#Prune`

**Issue:** afterSave runs after `store.Save` and before `followDecisionRecords`, the render and `spawnSync` (`board.go:249-269`), and `Prune` passes no rollback.
When `os.RemoveAll` fails, the entries are already pruned on disk, but their decision records are not followed and the board is neither rendered nor synced.
The caller gets `PruneResult{}` and an error.
A retry finds no entry left to prune, so it cannot redo the decision-record step.

### [LOW] The removal trigger is wider than the goal's

**Location:** `internal/boardengine/raddlestore.go#offBoard`

**Issue:** The goal says to remove a store once every filed entry and the run's own entry are done and pruned.
`offBoard` checks only that no slug the store names is on the board.
A part renamed, removed or merged away while still open therefore stops keeping the store.
The change description owns this as a design decision, but no ruling or added entry licenses it.
Narrowing it needs rename history the board does not keep, so it is the parent's call.

### [LOW] boardcli's package doc states a different removal rule

**Location:** `internal/boardcli/doc.go:84`

**Issue:** "Prune removes the store with the last entry the Sketch filed" leaves out the Sketch's own entry, which can outlive its filed parts.
It also disagrees with the rule this diff writes in `boardengine/doc.go` and in the `lym board raddle` help.

## Rejected

- Commit `803c0d186`'s `fix:` subject prefix (lens:code-affected-set, NIT): the repository documents no commit-subject convention, and its `main` mixes module prefixes and plain sentences. A fix would need a history rewrite, which this run refuses.
- `51d93e80f` alone does not build `internal/cleanupcli` (lens:code-affected-set): the branch tip builds, the verify gate judges the tip, and the next commit of the range repairs the call site.

## Focus notes

Every focus entry was driven:

- The store deletion is committed and pushed. `spawnSync` runs on every applied write, and the board pusher's `commitDirty` stages everything.
- A store with an in-flight run keeps its Sketch's entry on the board, so it is kept.
- A dry run and an apply agree when `ReadRaddleStore` fails: both report `[]` and remove nothing.
- First-parent `Log` diffs each commit against its first parent, so a deletion a merge brings in still shows. Reading `store.json` at `commit.SHA` tells a deletion from a modification.
- A reused slug gets one row per store, but each row's cost is wrong (F1).
- The new and edited tests check what their names say.
- The cleanup segment is F2. The docs are F5.
- The commit messages are covered under Rejected.
