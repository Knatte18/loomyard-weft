---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The feature-note check applies to draft tasks only, not to any entry labelled feature as proposed. The row covers releasing a draft task labelled feature, and the proposed check would also hold a project labelled feature whose members are all bugs, which the offer test offers (proj in internal/autonomyengine/release_test.go). A draft feature member still holds its project."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Fixer report, round 1

## Changes

- F1: `offered` in `internal/autonomyengine/release.go` asks the feature-note row for a draft task labelled `feature`.
  The `offerDrafts` comment and `internal/autonomyengine/doc.go` say so.
  The offer test gains a draft feature, `novel`, and its `draft` and `blocked` entries are relabelled from `feature` to `bug`.
  The stencil sentence in `autonomy-kind-draft-offer.md` is kept as the orch's own rule, narrowed to draft tasks.
- F2: `lym tenter approve` in the orch-choice row text and its row in `docs/overview.md`.
- F3: `LabelResearch` added to `internal/boardengine/labels.go` and used in `render.go`.
  The sweep skips a research note the research-note row gives the orch.
  The skip lists in `docs/overview.md` and `internal/dobbyengine/doc.go` and the research bullet of `board-policy.md` say so.
  What the review left unverified: `NoteView` carries no `depends_on`, and the skip does not test it.
- F4: `docs/overview.md` and `internal/darnengine/doc.go` limit the follow-up note to a run with `darn.report_dir` set.
- F5: `orch-role.md` and the orch-choice row text say an option another row covers keeps that row's cell.
- F6: `internal/beamcli/doc.go` sentence replaced.
- F7: `orch-role.md` go-ahead rule names the feature-note row.
- From the self-check:
  triage coverage leaves out a research note the orch promotes, as the sweep does;
  the research-note reading now takes the note's cell overrides, through `NoteView.Cells`, filled in `internal/beamcli/dobbytriage.go`;
  the draft-offer passage of `docs/overview.md`, the stencil sentence and the go-ahead rule's research-note row were brought in line.

### Red checks

- `TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull` failed with the feature check returning true: the first offer named `novel`.
- `TestTriageAgent/ASweepLineTakesTheNotesTriageDidNotTakeOncePerWait` failed with the sweep skip removed: the listing held `research-note`.
- `TestTriageStep_ListsCoveredNotesByCadenceAndLevel/AtFullTheSkipFlagAndTheFeatureLabelLeaveANoteOutAndEnhancementNotesComeIn`
  failed with the coverage exclusion removed (the line listed `orch-study`),
  and with the overrides ignored (the line lacked `operator-study`).

## Self-check

- fix-code-correctness 1, LOW, research note covered through `triage_types`: fixed.
- fix-code-correctness 2, LOW, skip ignores cell overrides: fixed.
- fix-code-consistency 1, MEDIUM, stale draft-offer passage in `docs/overview.md`: fixed.
- fix-code-consistency 2, LOW, stencil says draft where the code checks draft tasks: fixed.
- fix-proposal 1, LOW, skip ignores cell overrides: fixed (duplicate of fix-code-correctness 2).
- fix-proposal 2, LOW, research note covered through `triage_types`: fixed (duplicate of fix-code-correctness 1).
- fix-proposal 3, LOW, go-ahead rule omits the research-note row: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
