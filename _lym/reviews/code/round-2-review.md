---
verdict: APPROVED
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: consistency
    location: internal/loomcli/raddlewiring.go:249
    summary: "The comment above the steps-warning loop in the File seam still says the parent is told to move the steps a filed body names before their runs start. The filing write releases those tasks, and the warning is sent only after the save, so a run may already have started. Ruling arbiter-r1-34b548 (option b) orders this comment rewritten, and no commit of the range touches it."
    fix: "In internal/loomcli/raddlewiring.go, in raddleFileDeps' File seam, replace the two comment lines `// The filed tasks start with no further release,` and `// so the parent is told to move the steps a filed body names before their runs start.` with a comment saying that the filing write releases the filed tasks, so a filed task's run may already have started when the parent reads this warning. Keep the following line, `// A failed notice fails nothing: the filing landed, and a retry of the row files nothing again.`, unchanged. Change no code."
  - id: F2
    carries: F3
    severity: MEDIUM
    class: decision
    location: internal/boardengine/raddlefile.go#unparkedParts
    summary: "A part that stands under a park is filed draft, not released, while the entry says raddle files each task released. After the park lifts, the part stays draft until someone releases it by hand. The record's ruling arbiter-r1-772b50 accepts this gap, but no Added after Discussion entry records it, so the held finding cannot be closed here."
    fix: "Leave the code in place and defer to the run's parent. It is a choice between two options. (a) Accept that a parked part stays draft until someone releases it by hand after the park lifts. With the raddle-store guard in offerDrafts, it is never offered. Ruling arbiter-r1-772b50 already picks this option, so the parent only needs to record it as an Added after Discussion entry. (b) Build a release that follows the lifting of the park for raddle-filed parts. This task's entry does not ask for it, and the board note raddle-files-rel-followup-772b50 already tracks it as follow-up work."
prior:
  - id: F1
    status: resolved
    answer: "offerDrafts now reads the raddle store with boardengine.ReadRaddleStore(config.Path), and planOffers' qualifies drops every draft the store lists in an entry's Filed. A project unit is therefore held back while any of its draft members is raddle-filed. release_test.go adds split, filed on its own, and piece, filed through the project pieces, and the summary's offer claims now match the code."
  - id: F2
    status: open
    answer: Ruled in scope, and the ruling picked option (b), but the comment at raddlewiring.go:249-250 is unchanged and still says the parent is told before the runs start. Carried as F1, class consistency.
  - id: F3
    status: open
    answer: Ruling arbiter-r1-772b50 accepts the gap, but no Added after Discussion entry was listed to quote, so the held finding stays open. Carried as F2.
  - id: F4
    status: resolved
    answer: "finish now calls ReleaseParts only when current.PartsReleasedHash differs from the proposal's hash, and records the hash after a successful release. The release_parts, notify and end_entry halt rows assert the release count, and EachShapeFilesOnceWithItsStepsInOrder shows that another proposal's mark holds no release back. The hash in place of a bool is sound: a second beam filing in the same run still releases."
  - id: F5
    status: resolved
    answer: "RaddleFile.ReleaseParts is now in the requireSeam list in entries_raddle.go. Every RaddleFileDeps construction fills it: loomcli/raddlewiring.go, loomshed/raddlefile_test.go, shedrecipe/fixture_test.go and testkit/envkit/envkit.go. It also has a row in battencli's intentionallyNil table."
---

### [MEDIUM] Steps-warning comment still says the parent is told before the runs start

**Location:** internal/loomcli/raddlewiring.go:249

**Issue:** This carries round 1's F2.
Ruling arbiter-r1-34b548 keeps the release in the filing write and orders the fixer to rewrite the comment at lines 249-250, so it says a filed task may already have started when the parent reads the steps warning.
The range has no F2 commit.
The comment now reads "The filed tasks start with no further release, so the parent is told to move the steps a filed body names before their runs start."
That still says the parent is told before the runs start, which the ruling rules out.
The board package doc's warning wording, "to take before the run starts", names when the steps are due, not when the parent hears of them.
The ruling asks for no change there.

### [MEDIUM] A parked part is filed draft and stays draft after its park lifts

**Location:** internal/boardengine/raddlefile.go#unparkedParts

**Issue:** This carries round 1's F3.
`unparkedParts` leaves a part under a park out of the released set, because the board refuses to release a parked task.
Ruling arbiter-r1-772b50 accepts that gap.
A held finding closes only on an Added after Discussion entry, and no such entry was listed, so the finding stays with the parent.
`boardengine`'s doc, `loomshed`'s doc, the notice ("bar one under a park") and the summary's design decision all describe this behaviour the same way.

## Rejected

- A beam-shape filing's parts are drafts outside the raddle store from the board save until `store.json` is written.
  `FileRaddle` writes the store in its after-save hook.
  If that write fails, or the process dies first, the parts stay draft in a project that is not yet a beam, and the store does not list them.
  `offerDrafts` could then offer them once the quiet window passes.
  The row's retry writes the store through the `raddleFilingHeld` path, so this needs a failed store write and an idle run.
  It is a narrower case than round 1's F1, which this round's fix resolves.
  It is not BLOCKING, and an incremental round raises only BLOCKING findings, so it is not raised.
- A resume after a release that landed but whose `UpdateRaddleState` mark failed calls `ReleaseParts` again.
  That can only re-release a part someone set back to draft in that short gap.
  It is below BLOCKING, so it is not raised.

## Notes on the focus directives

- Draft offers: a task raddle filed and left draft is not offered, on its own or through its project.
  This holds for a beam-shape row halted at CreateBeam or ReleaseParts, and for a parked part after its park lifts.
  The only exception is the store-write window under Rejected.
  The summary's offer claims match the code.
- Steps warning: a run can start before the parent reads the warning.
  The comment disagrees with that and with ruling arbiter-r1-34b548 (the finding above).
  The package docs make no claim about timing.
- Parked parts: ruling arbiter-r1-772b50 accepts the gap, but the held finding has no added entry to close on, so it is carried (F2 above).
- Resume: `PartsReleasedHash` stops a repeat release after a halt at notify or at the entry's end, and the retry rows assert it.
- Seams: ReleaseParts is in the requireSeam list and filled in every seam set, as F5's answer lists.
