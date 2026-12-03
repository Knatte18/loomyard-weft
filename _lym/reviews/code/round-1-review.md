---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/driftengine/judgesnapshot.go#judgeAskCopies
    summary: The exemption admits the asks and report copies of every drift judge spawn, not only the judge's own ask the board entry licenses, and the summary's reason for that does not hold.
    fix: "In judgeAskCopies, replace `strings.HasPrefix(ask.Seed, judgeAskSeedPrefix)` with `ask.Seed == judgeAskSeed(spawnID)`, where spawnID is the open session mark's `SpawnID`, read through `ReadRecords(d)` (the `Scope.JudgeSession.SpawnID` field that openJudgeSession writes at verify.go:590 and both resume paths reuse at verify.go:460 and 1261). With an empty spawnID, return no copies. Update the judgeAskCopies and Changes doc comments, the doc.go lines 111-116 and the summary's second Design decisions bullet to say the exemption covers the session's own spawn's asks. In judgesnapshot_test.go, have the judge-ask rows record their asks under the seed of the spawn id the fixture's session mark holds; whether the fixture writes a session mark with a spawn id is unverified, so if it writes none, write the scope record with one in the row's before step."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/driftengine/judgesnapshot.go#judgeAskCopies
    summary: A judge-seeded ask added with, or renumbered to, the Number of a non-judge ask exempts that non-judge ask's report copy, which lies outside the bound doc.go states.
    fix: "In judgeAskCopies, return nil, nil when an earlier ask's Number differs from `before.Asks[i].Number`, and when two asks in `now.Asks` share a Number. Put both checks before the report paths are collected, so a report copy is exempted only for a Number that a judge ask alone holds."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/driftengine/judgesnapshot.go#judgeAskCopies
    summary: A kept ask record or snapshot copy that does not decode makes JudgeSnapshot.Changes fail with a bare error and no way forward, on every resume, where before the diff the guard named the file with its restore way forward.
    fix: "In judgeAskCopies, when `burlerengine.ReadParentAskCopy` fails on the records checkout's copy or on the snapshot's copy, return nil, nil instead of the error, so the record path is not exempt and checkoutChanges names it as changed with changedSince's restore way forward. Add one sentence to the judgeAskCopies doc comment saying a copy that does not decode exempts nothing."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/driftengine/judgesnapshot_test.go#TestJudgeSnapshot
    summary: No row pins the snapshot copy of the kept ask record; every new row passes unchanged if TakeJudgeSnapshot never copies asks.json, so the production case of a record that already holds a review ask before the judge's ask is answered is unguarded.
    fix: "Add one row to TestJudgeSnapshot, named for a judge ask answered beside an earlier review ask being no change. Its before step calls `recordTestAsk(t, f, \"2026-12-03T07:00:00.000000000Z\")`. Its after step records a judge ask with `recordTestAsk(t, f, judgeAskSeed(\"spawn-1\"))`, answers it with `burlerengine.AnswerParentAsk` as the JudgeAskAnsweredAndCommittedIsNoChange row does, and sets `f.records.Head, f.recordsChanged = \"records-2\", []string{\"_lym/kept/asks/ask-2.report.yaml\", testKeptAsksRel}`. Expect nil. If F1 lands, use the seed that F1's fix makes the session's own."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/driftengine/judgesnapshot.go#judgeAskCopies
    summary: A session whose snapshot was taken before this change has no asks.json copy, so a record that already held a review ask is named and the resume halts again on the same file, the reported bug.
    fix: "Pass the snapshot's records head (`s.Records.Head`) from Changes into judgeAskCopies. When the snapshot copy is absent and that head is not empty, read the record's base through `d.FileAt(head, recordRel)` and decode it as a `burlerengine.ParentAskRecord` with encoding/json; when FileAt answers not found, keep the empty base. Unverified: whether FileAt's relPath is relative to the worktree root, as recordRel is, or to the anchor (it calls fabricengine.AnchoredFileAt, which this review did not read). Convert recordRel to the base FileAt expects if they differ. Say in the judgeAskCopies doc comment that a missing copy falls back to the record as the snapshot's records head held it."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/driftengine/judgesnapshot.go#judgeAskCopies
    summary: A seed of the live ask record from its kept copy during the judge window rewrites the Report path of every done ask, review asks included, so lym's own write fails the in-place check and halts the run whenever the live path differs from the recorded one.
    fix: "In judgeAskCopies, compare an earlier ask with its snapshot entry after setting each side's Report to `filepath.Base(Report)`, so a Report path that only moved to another live directory does not count as a change. Keep reflect.DeepEqual for every other field."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/driftengine/doc.go:106
    summary: The package doc's snapshot line omits the kept ask record copy, and its exemption line names the whole `_lym/kept/asks` directory, though only asks.json and the report copies of drift judge asks are exempt, and only while the record keeps every earlier ask in place.
    fix: "In internal/driftengine/doc.go, change line 106 to say TakeJudgeSnapshot records the state of both checkouts, the decision record, the kept parent-review ask record and the capture's scratch directory. Change line 111 to say the kept copy of the parent-review ask record is exempt too, and so is the report copy of each drift judge ask it holds. Change line 112 to say this holds while the record keeps every ask the snapshot's copy held, in its place, and every ask it adds or changes is a drift judge's."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/driftengine/deps.go:62
    summary: The JudgeParent field doc describes only the ask seat, though the judge snapshot now also reads its Files to find the kept ask copies.
    fix: "In internal/driftengine/deps.go, after the line `// Nil asks the parent nothing.`, add `// Its Files also locate the kept ask copies the judge guard exempts; nil, or Files with no Kept directory, exempts none.`"
---

### [MEDIUM] The exemption admits every drift judge spawn's asks

**Location:** `internal/driftengine/judgesnapshot.go:465`

**Issue:** `strings.HasPrefix(ask.Seed, judgeAskSeedPrefix)` admits an ask of any judge spawn, with its report copy.
The board entry asks to allow "the parent-review ask records that lym itself writes for the judge's own ask".
So a judge session can edit an earlier spawn's ask entry or its report copy and the guard stays silent.
Lym's own writes in the window touch only the session's spawn:
the agreement gate uses `judgeAskSeed(want.SpawnID)`, and both resume paths reuse the mark's `SpawnID` (verify.go:460, 1261).
The summary's Design decisions bullet holds that restricting to the spawn id "would add no protection".
It would protect earlier spawns' asks.
Its claim that "a resume clears the earlier ask of the same session" holds only under autonomy, for an ended ask (`reaskParent`, verify.go:1005-1008).

### [MEDIUM] A colliding ask Number exempts a review ask's report copy

**Location:** `internal/driftengine/judgesnapshot.go:464-477`

**Issue:** The in-place check pins only an earlier judge ask's Seed, and a new judge-seeded ask is admitted whatever its Number.
The report paths come from `ask.Number`.
An ask given the Number of a Code-Review ask therefore exempts that ask's `ask-<n>.report.yaml` copy,
outside the bound doc.go states: "an edit of the kept ask copies that changes only drift judge asks".

### [MEDIUM] An undecodable ask copy turns a named change into a bare error

**Location:** `internal/driftengine/judgesnapshot.go:448-458`

**Issue:** `judgeAskCopies` returns `drift: read the kept ask record: …` on a decode failure, and `Changes` and `changedSince` pass it up (verify.go:693).
Before this diff a corrupted `asks.json` was named as a change with the restore way forward (verify.go:729).
Now the run errors with no way forward, and every resume errors the same way.
The judge session can reach the kept record, so its own edit can trigger this.

### [MEDIUM] No row pins the snapshot copy of the ask record

**Location:** `internal/driftengine/judgesnapshot_test.go:510-545`

**Issue:** `JudgeAskAnsweredAndCommittedIsNoChange` starts with no record, so its base is empty with or without the copy.
`ReviewAskEndedBesideAJudgeAskIsNamed` and `ReviewAskAddedIsNamed` expect a change, and an empty base names one too.
A broken copy path or copy read would bring back the reported halt whenever the record held a Discussion-Review ask before Drift-Verify, and every row would still pass.

### [LOW] A snapshot taken before the change still halts the resume

**Location:** `internal/driftengine/judgesnapshot.go:455`

**Issue:** The missing snapshot copy is read as an empty base (`before, _, err`).
A session opened before the upgrade, whose record held a review ask, has `asks.json` named.
`settleOpenSession` compares against that same snapshot and retakes it only when it is lost (verify.go:631-638), so the resume halts again.

### [LOW] Seeding from the kept copy changes review asks' Report paths

**Location:** `internal/driftengine/judgesnapshot.go:466`

**Issue:** When the live record is missing, the judge gate's `ReadParentAsks` seeds it.
`restoreParentReports` points every done ask's `Report` at the live path (parentreview.go:284-302), and `keepParentAsks` writes the record copy back.
Where the live path differs from the recorded one, a review ask changes, the in-place check fails, and lym's own write halts the run.

### [LOW] The package doc misstates the snapshot and the exemption

**Location:** `internal/driftengine/doc.go:106`

**Issue:** Line 106 lists what the snapshot records without the kept ask record.
Line 111 names the directory `_lym/kept/asks` as exempt, while the code exempts only `asks.json` and the drift judge asks' report copies, and only while every earlier ask is kept in place.

### [NIT] The JudgeParent doc omits its new reader

**Location:** `internal/driftengine/deps.go:62`

**Issue:** The field doc says only what the seat asks.
The judge snapshot now reads `JudgeParent.Files` to locate the kept ask copies, and a nil seat exempts none.

## Rejected

- The production path mapping: `KeptRecordPath` is under `AnchorPath`, and `worktreeRel` relates it to `WorktreeRoot`, the same mapping `appendedDecisionRecord` already uses for the decision record. It resolves into `records.Root` the same way in `TakeJudgeSnapshot` and `Changes`. No defect.
- `ReadParentAskCopy`'s lock: `TrackedFileLockPath` resolves the records checkout's `_lym` to that checkout's never-tracked lock directory, the same lock `keepParentAsks` writes under. The read creates nothing new in a compared checkout.
- The comparison between lym's write and its commit: the exemption is judged by content whether or not the copy is committed, and the report copy is written only for an ask the record already holds. It passes.
- Merge danger: the only new file is the snapshot directory's `asks.json`, which an older binary ignores and a newer binary reads as absent. `two-way` and `drift` stand.
