---
verdict: APPROVED
findings:
  - id: F7
    carries: F4
    severity: MEDIUM
    class: decision
    location: internal/fabricengine/replay.go#endedWalkFloor
    summary: "Local commits with no single first parent outside them (a head sharing no history with origin, or two lines on distinct outside parents) still get no floor from fabriccore.EndedWalkFloor, so a never-held slug walks the ledger's whole first-parent history under the board lock and the push lock. The arbiter ruling arbiter-r1-df9c95 in the record's Rulings section accepts this gap, but no added entry carries a title this round can quote, so the finding stays held here."
    fix: "No code change. A choice for the parent: accept the unbounded paged walk for these shapes, as ruling arbiter-r1-df9c95 already states (Accepted gap ... need no pre-lock split and no code change), or build the pre-lock split of BoltPullRule the record's added entry names for the case where no floor holds. Leave internal/fabricengine/replay.go endedWalkFloor and internal/fabriccore/endedrun.go EndedWalkFloor as they stand until the parent rules."
  - id: F8
    carries: F5
    severity: MEDIUM
    class: scope
    location: internal/fabricengine/broadsync_test.go
    summary: "No test fails when the floor does not reach the walk. The row ReplaySetsAsideTheCommitOfARunOriginEnded now pins the paging (dropping limit+1 in readEndedHistoryPage ends the history after page two and misses the line on page three), but its test ledger endedLedger.Runs builds runs with no Created stamp, so fabriccore.EndedHistoryFloor lifts the floor on every read and the row runs the unbounded walk. Dropping Floor from the endedCandidates that weftEndedCandidates returns in internal/fabricengine/pull.go, or from readEndedSet's call, passes every test."
    fix: "In internal/fabricengine/broadsync_test.go, let endedLedger.Runs read an optional created stamp written as slug@<RFC3339> on a line: split each field on the first @, set LedgerRun.Slug to the part before it and LedgerRun.Created to time.Parse(time.RFC3339, rest), and keep Ended true; plain slugs, which the other rows write, read as before. Then add a row to the same table beside ReplaySetsAsideTheCommitOfARunOriginEnded: in the board checkout commit endedLedgerFile as stale@2026-01-02T03:04:05Z, commit it again as other, and push the board to origin; then make one more board commit, not pushed, writing other and stale@2026-01-02T03:04:05Z, so the board head's ledger stamps stale and the floor is origin's tip. Commit _lym/shed/stale/notes.md in p.records, call pushCommitToOrigin on the records bare as the existing row does, run syncPush, and assert that no tag refs/tags/set-aside/stale/<short sha> exists, that _lym/shed/stale/notes.md still stands in p.records, and that origin's records branch equals p.records HEAD: the bounded walk stops at the floor and reads stale as not ended, while a walk of the whole history would find the ended stale@ line and set the commit aside. Unverified: that syncPush leaves the board's unpushed commit in place until weftEndedByOrigin reads it (read syncPush and the pair push's Bolt handling first), and that the row fails once Floor is dropped from weftEndedCandidates' return; check by dropping it once locally. If the board commit cannot stay unpushed through syncPush, the other choice is a tier1 test of weftEndedByOrigin's caller in the same file that drives retryWeftPush with the same board state."
prior:
  - id: F1
    status: resolved
    answer: "The rule is now fabriccore.EndedWalkFloor in internal/fabriccore/endedrun.go, pure, with the tier0 table TestEndedWalkFloor holding the known start, a linear chain, two lines on one parent, two outside parents and a root with its child; the engine's endedWalkFloor only reads first parents."
  - id: F2
    status: resolved
    answer: "Accepted the narrower form: fabriccore.EndedHistoryFloor lifts the floor only when a slug the tip's ledger does not hold has no stamp, so a stampless slug pruned before the floor still walks the whole history and is found; rows History_AStamplessSlugAbsentAtTheTipLiftsIt and History_AStamplessSlugTheTipHoldsKeepsIt pin it, and localLedgerRuns now stamps a run the local commits created and removed."
  - id: F3
    status: resolved
    answer: "weftEndedCandidates sets the floor, so it reaches both readWeftEnded on the lym fabric pull path and weftEndedByOrigin on the push retry. With no board commit ahead the floor is the board head, which origin's tip reaches, so the walk reads every ledger change past it; otherwise FirstParentsNotIn reads the board's own commits in one git run."
  - id: F4
    status: open
    answer: "Held by the parent. Ruling arbiter-r1-df9c95 accepts the gap, but the decision record lists no added entry since round 1 whose title could resolve it, so it is carried as F7."
  - id: F5
    status: open
    answer: "The paging half is fixed; the floor half, which the finding also named, is not, since the test ledger carries no created stamps and the floor is lifted on every read. Carried as F8."
  - id: F6
    status: resolved
    answer: "endedByOrigin's doc in internal/fabricengine/bolt.go now reads `the board's own commits the replay carries`, and endedWalkFloor's doc in internal/fabricengine/replay.go says `the board's own commits, local, start from`; dropping `the replay carries` there is right, since the weft reads that call the floor choice replay no board commit."
---

### [MEDIUM] Shapes with no single outside first parent keep the walk unbounded (held for the parent)

**Location:** `internal/fabricengine/replay.go#endedWalkFloor`

**Issue:** The shapes round 1 named are unchanged: `fabriccore.EndedWalkFloor` returns no floor for a local root line or for two outside parents, so `EndedHistoryFloor` passes an empty floor and the paged walk runs to the ledger file's first commit under the board write lock and the push lock.
The record's `## Rulings` entry `arbiter-r1-df9c95` accepts this gap and asks for no code change.
The review rubric says a ruling-settled finding is not raised again;
the prior-findings rule lets a held finding resolve only by quoting the title of an added entry, and the record lists none since round 1.
The two rules conflict here, and the stricter one is followed: the finding is carried, with a fix that changes no code.

### [MEDIUM] No test catches the floor failing to reach the walk

**Location:** `internal/fabricengine/broadsync_test.go`

**Issue:** The 130 later ledger commits in `ReplaySetsAsideTheCommitOfARunOriginEnded` put the ended line on the third page.
A first page that ended the history, or a later page read with a limit of 64 instead of 65, would miss it, so the paging is pinned.
The overlap drop itself is not, but a duplicate commit read twice is harmless.
`endedLedger.Runs` returns `LedgerRun{Slug: slug, Ended: true}` with no `Created`, so every slug the row asks about is stampless.
`EndedHistoryFloor` therefore returns an empty floor whenever the slug is absent at the tip, and the row never runs a bounded walk.
Bounding the walk under the locks is the change the added entry asks for, and nothing at the engine level checks it.
`TestEndedWalkFloor` pins the core's choice and the gitrepo rows pin the `^floor` flag, but neither notices when `Floor` goes missing between `weftEndedCandidates` or `readEndedCandidates` and `readEndedSet` or `readEndedStep`.

## Rejected

- Focus 1, the empty-floor callers. `goneEntryEnded` runs in the push rule's origin phase, which `PushSide` asks before its under-lock phase, so it holds neither the board lock nor a push lock. `landingRunDone` runs from `recordsPushCeiling` before `pushClassified` and from `UnsettledLandings`, under no board or push lock, and its slug is a landed run that origin's history holds. `readOriginEnded` runs in `ReconcileOrigin` after `judgeAgainstOrigin` has released the remote-refs locks; it takes neither the board lock nor the push lock and is not on the `lym fabric pull` path. Each still walks the whole history for a slug origin's ledger never held, as the change description states, but none does so under the locks the added entry names. `replayBoltOntoUpstream` passes no twin yet sets a floor from its commits ahead. No finding.
- Focus 2, where the floor rule lives. `EndedWalkFloor` and `EndedHistoryFloor` live in `fabriccore`, do no I/O and are tested at tier0. A stampless slug that the tip's ledger lacks lifts the floor, so a slug pruned before the floor is still found where the whole walk finds it. A stampless slug the tip holds is decided at the tip. No finding.
- Focus 3, the weft floor. A board head with no commits ahead is reachable from origin's tip, so the walk reads every ledger change past the head and then the head's own ledger, and the floor is right. Slugs the board head's ledger lacks get no stamp and lift the floor when the tip lacks them too. That keeps the walk unbounded for a weft run no ledger holds, against the added entry's literal wording, but it is the deliberate narrowing the change description states and no BLOCKING defect, so an incremental round raises nothing for it.
- On the Bolt path, `endedWalkFloor` reads each local commit's first parent one at a time, where the weft path reads them all in one git run. For a board whose origin history was squashed, every commit of the old chain counts as local, but `localLedgerRuns` already reads each of those commits once. This is not BLOCKING, so it is not raised.
- Paging mechanics: a later page always holds its start commit, which changed the ledger file under the same floor, so `page[overlap:]` never slices an empty page. The floor is appended only once the history ends, and `^floor` keeps git from listing it twice.
