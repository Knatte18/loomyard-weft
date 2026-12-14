---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/fabricengine/replay.go#endedWalkFloor
    summary: The rule that chooses the ended-set walk's floor (twin first, else the one first parent outside the local commits, else none) is decided in fabricengine, interleaved with git reads, and no tier0 row pins it, against PATTERN-fabric-core.
    fix: "Move the floor choice into internal/fabriccore/endedrun.go as a pure exported function, such as `EndedWalkFloor(local []string, firstParents map[string]string, twin string) string`, holding the same rule: a non-empty twin is the floor; otherwise the one first parent among local's commits that is no local commit, and empty for none or more than one. In internal/fabricengine/replay.go, replace endedWalkFloor's body with the reads alone: read each local commit's first parent through firstParent into the map and call the core function; keep both callers (bolt.go readEndedCandidates and Bolt.endedByOrigin) unchanged otherwise. Add tier0 rows to the `next` table or a sibling table in internal/fabriccore/endedrun_test.go for: the twin wins over a parent; a linear chain L1, L2 on P gives P; two distinct outside parents give empty; a root commit (parent empty) and all-local parents give empty. The page-length end test and appending the floor in readEndedHistoryPage are read mechanics and may stay in the engine."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/replay.go#endedWalkFloor
    summary: A slug with no created stamp, such as a run origin ended and pruned before the floor whose design file or decision record a local commit then writes, now reads as not ended at the floor where the full walk found it and set the commit aside, so the replay sends the pruned run's files back to origin.
    fix: "Bound the walk only when every slug asked about carries a created stamp: in the floor choice (in the core function F1 adds, or in endedWalkFloor if F1 is not taken), take the slugs' created map and return an empty floor when any slug has no entry in it. A stamped slug cannot match an entry older than the floor, as the change description argues, so the bound keeps the never-held case the record names; a stampless slug is one the local head's ledger no longer holds, which origin's history decides where it last held it. Add a tier0 row for a stampless slug giving an empty floor. Evidence: boardengine.FabricReplay.CommitRuns (internal/boardengine/replay.go:157-165) claims a slug from a design-file or decision-record path whether or not board.json holds it; localLedgerRuns stamps only slugs head's ledger holds; CreatedStampMatches matches every run for an empty stamp."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/fabricengine/pull.go:670
    summary: Within `lym fabric pull`, the weft pull's ended read (weftEndedByOrigin, under the weft push and write locks from lockWeftForReplay) passes an empty floor, so a run whose board entry was created locally and not yet pushed still walks the ledger file's whole first-parent history, the case the record's added entry asks to bound.
    fix: "In weftEndedByOrigin (internal/fabricengine/pull.go), pass a floor read from the Bolt checkout instead of an empty one: the Bolt's local commits ahead of its upstream (candidates.board CommitsNotIn its head and candidates.boltTip) give the floor through endedWalkFloor with an empty twin, as replayBoltOntoUpstream does. With no Bolt commits ahead, use candidates.boltTip's merge base with the Bolt head when it lies on the upstream's chain, else leave the floor empty. Unverified: whether the weft candidates' created stamps (weftEndedCandidates) cover every slug, which F2's stamp condition then needs; read weftEndedCandidates past line 720 before applying."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/fabricengine/replay.go#endedWalkFloor
    summary: Local commits with no single first parent outside them (a head sharing no history with origin, or two lines with distinct outside parents) get no floor, so a never-held slug still walks the whole history under the board lock and the push lock, where the record's added entry says to do the pre-lock split if no bound holds.
    fix: "A choice for the parent: accept the unbounded walk for these shapes, which the change description names under Design decisions, or build the pre-lock split of BoltPullRule the record names for the case where no floor holds. Leave the code as it stands until the parent rules."
  - id: F5
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/fabricengine/broadsync_test.go
    summary: No test fails if a later page of the ledger history is read wrongly (the overlap drop and limit+1 in readEndedHistoryPage) or if the floor is not passed through to the walk; the endedrun_test rows drive EndedSetNext on made-up facts and the gitrepo rows pin the git flags only.
    fix: "Add a row to the existing table of the broad test in internal/fabricengine/broadsync_test.go that holds `ReplaySetsAsideTheCommitOfARunOriginEnded`: origin's ledger file (endedLedgerFile) gets the ended run's line, then more than 64 further commits that change the ledger file without it, so the run is decided only on the second page; the local commit of that run is still set aside under its set-aside tag. Unverified: that the table's fixture lets a row make origin commits before the local one; read the table's setup at broadsync_test.go:311-360 first. Unverified too that the row fails when readEndedHistoryPage's overlap is broken; check by breaking it once locally."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: internal/fabricengine/bolt.go#endedByOrigin
    summary: The doc comments of endedByOrigin and endedWalkFloor call local the commits upstream lacks, but the realign caller passes the commits past the last-held tip, a subset of those.
    fix: "In internal/fabricengine/bolt.go endedByOrigin's doc, replace `that local, the commits upstream lacks, change` with `that local, the board's own commits the replay carries, change`; in internal/fabricengine/replay.go endedWalkFloor's doc, replace `local, the commits the upstream lacks, start from` with `local, the board's own commits the replay carries, start from`."
---

### [BLOCKING] The floor rule lives in fabricengine with no tier0 row

**Location:** `internal/fabricengine/replay.go#endedWalkFloor`

**Issue:** PATTERN-fabric-core holds deciding rules in `fabriccore`, tested at tier0, with the engine reading facts and holding broad flow tests only.
`endedWalkFloor` decides which commit bounds the ended-set walk: the twin wins, otherwise the single first parent outside the local commits, and none for zero or several.
That is a rule with corners, and the diff puts it in the engine beside the git reads, where no test pins it at all.
`EndedSetFacts.Floor` documents the contract in the core, but no core code computes or reads the floor.

### [MEDIUM] A stampless slug pruned before the floor reads as not ended

**Location:** `internal/fabricengine/replay.go#endedWalkFloor`

**Issue:** The floor bounds the walk on the premise that no slug of the local commits can appear in origin's history older than the floor.
`FabricReplay.CommitRuns` claims a slug from any design-file or decision-record path, so a local commit can touch a run whose ledger entry origin pruned before the floor.
That slug has no created stamp, since `localLedgerRuns` stamps only slugs the head's ledger holds, and an empty stamp matches every run.
The full walk found it in older history and set the commit aside; the bounded walk stops at the floor and replays it onto origin.
The change description's argument covers stamped slugs only.
The record's added entry asks for a bound where the slugs can appear, which fails for this shape.

### [MEDIUM] The weft pull's ended read stays unbounded for a never-held slug

**Location:** `internal/fabricengine/pull.go:670`

**Issue:** `weftEndedByOrigin` runs inside `lym fabric pull`, under the weft's push and write locks, and passes an empty floor.
A run whose board entry is created locally and not yet pushed, with weft commits ahead, is the never-held slug the record's added entry names.
The walk pages through the whole ledger history for it.
Each page is a fast git call now, but every ledger-changing commit still costs a blob read.

### [MEDIUM] No floor for local commits without a single outside parent

**Location:** `internal/fabricengine/replay.go#endedWalkFloor`

**Issue:** For a head that shares no history with origin, or for local lines with distinct outside first parents, `endedWalkFloor` returns no floor.
The walk then stays unbounded under the board lock and the push lock.
The record's added entry says to do the pre-lock split when no bound holds.
The change description accepts the gap under Design decisions instead.
Only the parent can choose between the two.

### [MEDIUM] Paging past the first page and the floor's wiring have no test

**Location:** `internal/fabricengine/broadsync_test.go`

**Issue:** The bound and the paging are the fix for the spin, which broke before.
The new `endedrun_test.go` rows drive `EndedSetNext` over made-up facts, and the gitrepo rows pin `--max-count` and `^floor`.
No test reads a ledger history longer than `endedHistoryPageSize`, so `readEndedHistoryPage`'s overlap drop and `limit+1` are unpinned.
No test fails either if a caller drops the floor.

### [LOW] Doc comments misname the local commits on the realign path

**Location:** `internal/fabricengine/bolt.go#endedByOrigin`

**Issue:** On the realign path, `realignOrReplayBoltOntoUpstream` passes `facts.Local`, the commits past the last-held tip.
Upstream lacks more than those commits, so these docs are wrong there: `endedByOrigin`'s "the commits upstream lacks" and `endedWalkFloor`'s "the commits the upstream lacks".

## Rejected

- A floor reachable from origin's tip but off its first-parent chain leaves part of the ledger history unread. The board branch is replayed linear, so no reachable shape produces it.
- Focus item 5: the decision pass in `readEndedCandidates` and the replay in `realignOrReplayBoltOntoUpstream` take the local commits and the twin from the same `RealignFacts`, gated on the same `RealignBase`. So they derive the same floor. Not a defect.
- Focus item 6: the paging neither drops, repeats nor ends early. A later page's start commit is listed again by the same walk, so `page[overlap:]` never meets an empty page. Exactly 64 commits end on an empty second page. The switch from go-git's all-parent walk to `--first-parent` is sound on the linear board branch. Not a defect.
- Merge danger `two-way` with blast radius `fabric`: the diff changes no record format or config meaning, pushes nothing new and deletes nothing. The call holds.

## Focus departures

- "The readEndedSet callers that pass an empty floor (pull.go weftEndedByOrigin, pushclassified.go goneEntryEnded, landing.go landingRunDone, originreconcilemoves.go readOriginEnded): which run under the board lock or the push lock, or on the `lym fabric pull` path, and can a never-held slug still walk the whole ledger history there?" — The weft pull's lock context was established (F3). The lock contexts of `goneEntryEnded`, `landingRunDone` and `readOriginEnded` were not read this round. All three pass an empty floor, so a never-held slug walks the whole history there too.
