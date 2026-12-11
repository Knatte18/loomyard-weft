---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/autonomyengine/release.go#planOffers
    summary: "Raddle-filed tasks can still be draft, and the autonomy module still offers them. This contradicts the entry's point that no draft offer is forwarded for a task raddle filed. A beam-shape row halted at CreateBeam or ReleaseParts leaves its parts draft, and after the 10-minute quiet window they are offered through their project, which is not yet a beam. If the orch releases them, they start under the parent before the beam exists, which is the hazard the beam ordering exists to prevent. A parked part whose park is later lifted is offered as well."
    fix: "In internal/autonomyengine/release.go, have planOffers, or offerDrafts before it calls planOffers, read the raddle store with boardengine.ReadRaddleStore on the board's directory. Skip every draft task whose slug the store lists in a RaddleStoreEntry's Filed. A project unit whose draft members are all raddle-filed must also not be offered. Add a row to the existing planOffers table test in internal/autonomyengine/release_test.go: a draft task the store lists as filed is not offered. In the same change, correct _lym/landing/summary.md. Replace the claim 'Since no filed task is a draft, the autonomy module has no draft offer to forward for one' and the design-decision sentence that says a parked part may be offered, so both state that raddle-filed drafts are never offered. Unverified: how the module reaches the board directory. Its Board seam returns a *boardengine.Board and a boardengine.Config (internal/autonomyengine/module.go:59). I did not read which of these exposes the board path."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/loomcli/raddlewiring.go:249
    summary: "A filed task whose body names a step a run's session is refused is now released in the filing write. The steps warning reaches the parent only after the save, and a failed notice is only logged. The parent's dobby can therefore start the run before anyone moves those steps, though the warning's own way forward says to move them before the run starts. The changed comment also says the parent is told in time."
    fix: "Defer to the run's parent, since the entry asks for every task to be filed released and gives no rule for this case. It is a choice between two options. (a) Hold such a task draft: in internal/boardengine/raddlefile.go FileRaddle, drop from the released set every part that filedStepsWarning would warn for, as unparkedParts already drops a parked part. State that exception in the FileRaddle doc, the raddleFiledNotice text and the package docs. (b) Accept the race, and rewrite the comment at internal/loomcli/raddlewiring.go:249-250 to say that the filed task may already have started when the parent reads the warning. Whichever choice the parent rules, the comment must stop saying that the parent is told before the runs start."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/boardengine/raddlefile.go#unparkedParts
    summary: "A part that stands under a park is filed draft, not released. The entry says raddle files each task released. The board's park rule forbids that release (checkParkedReleases, park.go:96), and once the park is lifted the part waits as a draft. The record's Rulings section holds no ruling on this departure."
    fix: "Leave the code in place and defer to the run's parent. It is a choice between two options. (a) Accept that a parked part stays draft until the park is lifted and is then released by hand. With F1's guard it is never offered. (b) Build a release that follows the lifting of the park for raddle-filed parts, which this task's entry does not ask for, as a board note for a new task."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomshed/raddlefile.go#finish
    summary: "finish calls ReleaseParts on every resume of a beam-shape row, including a resume after a halt at the notice or the entry's end. A part someone deliberately set back to draft after the first release is therefore released again, so the hold is undone."
    fix: "Add a parts_released bool key to RaddleState in internal/loomshed/raddlestate.go, beside notice_sent. In finish, call p.deps.ReleaseParts only when the state's PartsReleased is false. After the call succeeds, set PartsReleased with UpdateRaddleState, as finish already does for NoticeSent. Extend the existing halt-and-retry row for release_parts in TestRaddleFile (internal/loomshed/raddlefile_test.go) so that it asserts that a retry after a halt at notify does not call ReleaseParts again."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shedrecipe/entries_raddle.go:126
    summary: "The new RaddleFile.ReleaseParts seam is missing from the list of seams that are refused when nil at construction. CreateBeam and every other seam finish calls are on that list. A nil ReleaseParts therefore panics in a beam-shape run instead of being refused when the row is built."
    fix: "Add {\"RaddleFile.ReleaseParts\", deps.ReleaseParts} to the requireSeam list in internal/shedrecipe/entries_raddle.go, after the CreateBeam row. Give it a no-op value wherever a no-op seam set fills the RaddleFile seams for that construction, which the lens named as internal/testkit/envkit/envkit.go and internal/shedrecipe/fixture_test.go (unverified: I did not read those files). Add a RaddleFile.ReleaseParts row to the intentionallyNil table in internal/battencli/wire_seams_test.go, beside RaddleFile.CreateBeam."
---

### [MEDIUM] Raddle-filed drafts are still offered by the autonomy module

**Location:** internal/autonomyengine/release.go#planOffers

**Issue:** The entry says that no draft offer is forwarded for a task raddle filed.
The diff depends on no filed task being draft, but two cases leave one draft:

- A beam-shape row that halts at `CreateBeam` or `ReleaseParts` (`internal/loomshed/raddlefile.go`, `finish`).
  `planOffers` offers its parts through the beam project, which has no status and is not yet a beam.
  A release by the orch would start them under the parent.
- A parked part, once its park is lifted.

The change description says the module "has no draft offer to forward", which is false in the first case.

### [MEDIUM] The steps warning now arrives after the filed task is released

**Location:** internal/loomcli/raddlewiring.go:249

**Issue:** `FileRaddle` releases the parts in the board write (`raddlefile.go:155-157`).
The steps-warning notices are sent only after the write returns, and a failed notice is only logged.
The warning text in `outsidesteps.go:76-77` tells the parent to move the steps before the run starts, which can no longer be relied on.
Under the old filing, the parent released each task and could act on the warning first.

### [MEDIUM] A parked part is filed draft against the entry's "every task released"

**Location:** internal/boardengine/raddlefile.go#unparkedParts

**Issue:** The board refuses to release a task under a park, so the diff files a parked part as draft.
That deviates from the entry, and no ruling covers it.
The summary records it as the writer's own design decision.

### [LOW] Resuming a beam row releases a deliberately re-drafted part again

**Location:** internal/loomshed/raddlefile.go#finish

**Issue:** `finish` runs on every `Call` that reaches it, and the beam branch calls `ReleaseParts` on every run.
`ReleaseRaddleParts` releases every unparked draft among the slugs.
No state marks the release as done, as `NoticeSent` does for the notice.

### [LOW] ReleaseParts seam missing from the nil-seam refusal list

**Location:** internal/shedrecipe/entries_raddle.go:126

**Issue:** The list at `entries_raddle.go:113-127` refuses a nil `CreateBeam`, `Notify` and the other seams when the row is built.
`ReleaseParts` is missing from it, so a missing wiring shows up as a panic at run time.

## Rejected

- The stencil line "every open task another raddle run filed, which `lym board raddle <slug>` prints": not a defect.
  The command prints one Sketch's approved proposal for a slug, the same as it did for the old "draft" wording.
  The change of word from draft to open is right now that raddle-filed tasks are released.
- The release in `FileRaddle` against the rules of the set-status path: no defect.
  `applyDraftRule` skips the released set, and `stampReleases` stamps it.
  `checkParkedReleases` and `checkRaddleWaits` run over the same write, and `unparkedParts` uses the same reading of parks as `checkParkedReleases`.
  `depends_on` and grouping-project parts were validated by `store.UpsertTask` with an empty status in the same write.
- A retry after a failed store write losing the release: no defect.
  The releases are part of the `board.json` save that comes before `afterSave`, and the held-entries branch needs no second release.
- The affected-set lens's comment-mismatch finding on `raddlewiring.go:249-250` is merged into F2, and the scope lens's beam-halt finding is merged into F1.
