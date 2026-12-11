---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/raddlefile.go#releaseUnparkedRaddleParts
    summary: A park lifted after a beam-shape filing and before Raddle-File step 4 releases the filed parts before their project is a beam, so a part can start under the parent, breaking the beam shape's rule that none starts before its beam exists.
    fix: "Make releaseUnparkedRaddleParts skip a part the filing still holds draft for its beam. The raddle store does not record that today, since RaddleStoreEntry holds the same Project for the project and the beam shape, so add the marker. In internal/boardengine/raddlestore.go add a field to RaddleStoreEntry, for example `HeldForBeam bool` with json tag `held_for_beam,omitempty`. In writeRaddleStore (internal/boardengine/raddlefile.go) set it when f.ProjectEntry != nil and !f.ReleaseParts. In releaseUnparkedRaddleParts, after the Holds lookup, skip the task when entry.HeldForBeam and the task in after whose slug is entry.Project has Beam false (Task.Beam, internal/boardengine/task.go:70). Step 4's ReleaseRaddleParts still releases the parts once the beam exists, and a part parked at step 4 is released by the later lift as now. Add a row to the new subtest in internal/boardengine/raddlefile_test.go: a beam-shape filing (ProjectEntry set, ReleaseParts false) under a parked project, with the park lifted before any beam is made, asserting that the part stays draft. Unverified: that the CreateBeam path sets Task.Beam on the project entry before ReleaseParts runs; the fixer reads the beam-creation code CreateBeam is wired to before relying on it, and if it sets no field the board reads, a filing-level state in the store must stand in for it. Also correct the prose that the change made untrue for the beam shape: internal/boardengine/doc.go:315-316, the FileRaddle doc at raddlefile.go:106-108, and internal/loomshed/doc.go:193-195."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/raddlefile.go#releaseUnparkedRaddleParts
    summary: The selection releases any filed draft whose park lifts, including a filed part that was released, set back to draft by hand and parked later. The Goal asks only for parts the filing left draft because of a park, and finish (internal/loomshed/raddlefile.go:559-560) deliberately keeps such a hand draft.
    fix: "Tie the release to a part the filing itself left draft. Have FileRaddle record, in the store entry writeRaddleStore writes, the parts it filed draft under a park, for example a `HeldUnderPark []string` field (json `held_under_park,omitempty`) on RaddleStoreEntry. That is the slugs of f.Parts that unparkedParts left out when f.ReleaseParts holds. In releaseUnparkedRaddleParts, release only a task the entry lists there instead of any slug in entry.Filed. A part step 4 of the beam shape skips because it is parked would need the same record, written by ReleaseRaddleParts or by a store update in step 4. Unverified: whether a store write outside FileRaddle's afterSave is allowed under the store's done-marker contract (writeRaddleStore writes store.json last as the done marker), which the fixer checks in raddlestore.go and replay.go storeSetAsideReason before choosing where the record is written. Add a row to the new subtest: a filed part released at filing, set to draft, parked and then unparked, asserting it stays draft."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/boardengine/replay.go:613
    summary: A park lift and a raddle filing made on different machines' boards meet only in the replay, which merges the park as a field and saves without boardCriticalSectionRollingBack. So a part filed draft under a park whose lift landed on origin first, or the reverse, stays draft and is never offered, which is the stuck state the Goal removes.
    fix: "Choose one. (a) Accept the gap for writes that meet only in a cross-machine replay, and state it where the park release is documented (internal/boardengine/doc.go:315-317). (b) Run the release in the replay too: before the save at replay.go:613-618, call releaseUnparkedRaddleParts with origin's tasks as loaded before the replay and store.tasks after it, and with the raddle store read from req.Dir after the store files are applied, then stamp the releases. Unverified for (b): that the replay holds origin's pre-replay task list at that point and may change an entry's status beyond what either commit wrote; the fixer reads replayRun in replay.go before building it."
  - id: F4
    severity: NIT
    class: consistency
    origin: handler
    location: internal/loomshed/raddlefile.go:615
    summary: In raddleFiledNotice the inserted relative clause makes the clause that follows, about starting once the tasks it depends on have landed, read as part of the clause about the parked task rather than as the predicate of every filed task.
    fix: "Reword the notice's tail so each clause has its own subject, for example: `every filed task is released, bar one under a park, which is released once its park lifts; each starts once the tasks it depends on have landed`."
---

### [BLOCKING] A park lift releases beam-shape parts before their beam exists

**Location:** `internal/boardengine/raddlefile.go#releaseUnparkedRaddleParts`

**Issue:** A beam-shape filing calls `FileRaddle` with `ReleaseParts` false (`internal/loomshed/raddlefile.go:133-134`, `internal/boardengine/raddlefile.go:156-159`), and its afterSave writes `Filed` to the store (`raddlefile.go:373`).
`releaseUnparkedRaddleParts` checks only whether the task is draft before and after, whether a park lifted, and whether `Filed` lists the slug (`raddlefile.go:253-268`).
Suppose a park over a part lifts in the window between the filing and step 4's `CreateBeam`; the part's own park, the park on the Sketch's project, and a park set after the filing all count.
The part is then released while its project is not yet a beam, so the parent's dobby can start it under the parent.
The window stays open as long as step 4 is halted (`loomshed/raddlefile.go:563-565`).
The change's own summary lists this window under "To check by hand"; no ruling accepts it.

### [MEDIUM] The release also overrides a filed part set back to draft by hand

**Location:** `internal/boardengine/raddlefile.go#releaseUnparkedRaddleParts`

**Issue:** The selection is "draft before and after, park lifted, listed in Filed".
Take a part released at filing, set back to draft by the operator, and parked later: lifting that park releases it, undoing the hand draft.
The Goal (`_lym/discussion/decision-record.md:4-6`) asks only for parts the filing left draft because the board refused to release them.
The summary's design note covers only a set-back made in the same write as the lift.

### [MEDIUM] A lift and a filing that meet in a cross-machine replay leave the part draft

**Location:** `internal/boardengine/replay.go:613`

**Issue:** The board doc says a park is merged by the replay as a field (`internal/boardengine/doc.go:318`).
The replay saves at `replay.go:613-618` with no release rule.
Take a filing that one machine made under a park, and a park lift that another machine made on a board without the filed parts, in either order.
The two meet only in the replay, so the part lands draft with no park over it.
`offerDrafts` (`internal/autonomyengine/release.go:186-188`) still skips it, so it stays draft until someone releases it by hand: the state the Goal removes.
Whether to extend the replay is a choice about the replay's merge contract, so it is raised as `decision`.

### [NIT] The notice's last clause now reads as part of the clause about the parked task

**Location:** `internal/loomshed/raddlefile.go:615`

**Issue:** "every filed task is released, bar one under a park, which is released once its park lifts, and starts once the tasks it depends on have landed": the "and starts" clause now follows the relative clause, so it can read as the parked task's alone.

## Rejected

- The code-scope lens's MEDIUM scope finding on `releaseUnparkedRaddleParts` merges the beam-shape release and the release of a hand draft; it is the same defect as F1 and F2, kept there.
- A renamed filed part, renamed in the lifting write or an earlier one, is not released on the lift, since `Filed` holds the slug from filing time. It is no finding: `offerDrafts` applies the same `Filed` test, so it offers the renamed draft to the orch and the part is not lost.
- `RaddleStore.Holds` returning the first match, a Sketch slug before a filed slug: no finding. The slug rule (`checkNewSlugs`) refuses a new slug the store holds, so a filed part cannot share a stored Sketch's slug.
- The refusal while the store is unreadable reaches lifts over hand-made drafts too. The commit message, the doc comment and `doc.go:317` all state that scope, and it mirrors `checkNewSlugs`; no finding.
- The release added before the later checks: those checks see the release, but none refuses it. `checkParkedReleases` reads the parks after the write, and `checkParkChanges` still refuses a park change by a session that is not the operator's or an orch's. Triage and intake refuse a project change on their own. A run agent could already move a draft out of a parked project and release it in one write. No finding.
- Missing tests for the unreadable-store refusal, an entry's own park being lifted, and a lift by a project move: under the rubric's test economy, a missing test for a single refusal or branch is no finding.
- Merge danger `two-way` and blast radius `board`: the diff changes no record format or config meaning and deletes nothing. No finding.
