---
verdict: APPROVED
findings:
  - id: F1
    carries: F3
    severity: MEDIUM
    class: scope
    location: internal/boardengine/doc.go:319
    summary: "Ruling arbiter-r1-51b9b4 settles F3 as option (a) and orders one doc sentence, which the diff does not carry. The park-release paragraph of internal/boardengine/doc.go says only that the replay merges a park as a field. It never says that a park lift and a raddle filing meeting only in a cross-machine replay (internal/boardengine/replay.go, the save near line 613, which runs no boardCriticalSectionRollingBack) release nothing and leave the part draft until a hand release."
    fix: "In internal/boardengine/doc.go, in the Park section, replace the line `// A park is no scope change, so a run-held entry takes it, and the replay merges it as a field.` with two lines: `// A park is no scope change, so a run-held entry takes it, and the replay merges it as a field and releases nothing:` and `// a part whose filing and park lift meet only in a cross-machine replay stays draft until someone releases it by hand.` No code change. The ruling asks only for this paragraph. The FileRaddle doc comment and internal/loomshed/doc.go stay as they are."
prior:
  - id: F1
    status: resolved
    answer: "writeRaddleStore sets RaddleStoreEntry.HeldForBeam when f.ProjectEntry is set and f.ReleaseParts is false, which internal/loomshed/raddlefile.go:443 passes only for the beam shape. releaseUnparkedRaddleParts skips a held part while no task in after is the project with Beam set. ReleaseRaddleParts is unchanged, so step 4 still releases the unparked parts once the beam exists. LiftingAParkHoldsABeamShapesPartsUntilTheProjectIsABeam drives both sides of this."
  - id: F2
    status: resolved
    answer: "The fixed-differently answer holds. The selection now requires a zero Released stamp before the write, and a released task keeps its stamp when set back to draft. A part released at filing, set back by hand, parked and unparked therefore stays draft, and the new subtest's last block asserts exactly that. No new store record is written, so the store.json done-marker contract is untouched."
  - id: F3
    status: open
    answer: "Ruled in scope, and the arbiter ruling arbiter-r1-51b9b4 picks option (a) with a doc sentence, which is not in the diff. Carried as F1."
  - id: F4
    status: resolved
    answer: "raddleFiledNotice now reads `...which is released once its park lifts; each starts once the tasks it depends on have landed`, so each clause has its own subject."
---

### [MEDIUM] The replay gap the arbiter ruled on is not documented

**Location:** internal/boardengine/doc.go:319

**Issue:** The record's ruling arbiter-r1-51b9b4 accepts the cross-machine replay gap (option (a)) on the condition that the park-release paragraph of `internal/boardengine/doc.go` states it.
That paragraph should say that the replay merges the park as a field and releases nothing, so such a part stays draft until a hand release.
The diff adds four lines to the paragraph about the direct-write release, the beam hold and the unreadable-store refusal, but nothing about the replay.
The paragraph's existing sentence, `A park is no scope change, so a run-held entry takes it, and the replay merges it as a field.`, says nothing about the release.
Read next to the new lines, it leaves a reader to assume the replay releases the part too.
The replay save in `internal/boardengine/replay.go` (around line 613) calls `store.Save` directly and never reaches `releaseUnparkedRaddleParts`, so the doc's silence misleads.

## Focus departures

None. Each focus entry was driven and settled from the code:

- Beam-shape hold: `HeldForBeam` is written in `writeRaddleStore` only when the filing has a project entry and does not release its parts. It is read only in `releaseUnparkedRaddleParts`. Step 4's `ReleaseRaddleParts` is unchanged and still releases the parts once the beam exists. Not a defect.
- Hand drafts: the lift releases only a draft with no release stamp, so a part released before and set back by hand stays draft. The new field sits inside the `store.json` that `writeRaddleStore` already writes last, so no record is added outside the done marker. Not a defect.
- Prose: the boardengine doc, the FileRaddle doc comment and the loomshed doc state the beam-shape release correctly. The replay case is missing from the boardengine doc (F1 above).

## Rejected

- Lifting a park over a draft that nobody filed through raddle is now refused while the raddle store is unreadable, and the refusal names no way forward. `internal/boardengine` is not bound by PATTERN-refusal-way-forward, and the slug rule already refuses writes this way, so this is no finding.
- A beam-shape store record written before this change has no `held_for_beam`, and the change description lists this under its by-hand checks. Under the incremental rule it is below BLOCKING, so it is not raised.
- The two new subtests each cover a behavior no existing test covers, and they assert literal states, so test economy holds.
