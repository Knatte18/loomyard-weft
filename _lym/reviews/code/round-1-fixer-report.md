---
dispositions:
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
  - id: F8
    disposition: fixed
---

## Changes

- **F2** (`2d22f4dca`, `b5ce40efd`): `triageNotes` reads the autonomy level of the `board.bundled_fixes_project` project once per read
  and carries it on `NoteView.BundledFixesReading`.
  `orchReleases` requires the release-draft row to give the orch the release there too for a line of two or more notes, the only lines that can bundle.
  The unverified fact holds: `TaskSettingChainFromBoard` resolves a project slug with no worktree (`worktreeAnchor` answers absent with no error).
  `docs/overview.md`, `internal/dobbyengine/doc.go` and the `ActionReleaseDraft` comment say so.
- **F3** (`79d27bb4c`): both role texts leave a task of an ordinary project a draft, for the draft offer to release with its project.
  `ac72ee038` corrects the sentence in `role-triage.md` that said a line's same-step ask keeps every task out of the draft offer.
- **F4** (`79d27bb4c`): both texts add each still open task released since the line was sent that shares a module label.
- **F5** (`79d27bb4c`, `ac72ee038`): both texts drop a wait on a note that became no task or on a task left a draft,
  name the bundle's task for a folded note, and drop a wait that would close a cycle.
  Body-declared waits stay.
  The optional doc-comment sentence was not added.
- **F6** (`2d22f4dca`): `triageNotes` leaves out a task that waits on the note or on the note's project.
  The walk moved from `autonomyengine` to `boardengine.Reaches` over `Dependencies.WaitEdges`, which both callers use.
- **F7** (`2d22f4dca`): the board config load error is wrapped.
- **F8** (`2d22f4dca`): the subtest is now `AReleaseDraftReadingAtOperatorKeepsTheDraftOffer`, a table that also holds the F2 rows.

## Red checks

- `OneNoteOfTheLineHeld` and `BundledFixesProjectBelowFull` failed with `orchReleases` changed to release when any note reads orch.
- `LoneNoteNeverBundles` failed with the bundle condition changed to hold for one note.
- `TestHubIntakeDeps_ReadsTheBoard` (tier 1) failed with the `Reaches` skip removed, listing `waits-on-note` and `waits-on-project` as waits,
  and with `BundledFixesReading` set to nil.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the draft-offer sentence in `role-triage.md` disagreed with the F3 exception: fixed.
- fix-code-consistency, LOW, the `ActionReleaseDraft` comment lacked the F2 condition: fixed.
- fix-proposal, MEDIUM, the drop rule discarded body-declared orders: fixed.
- fix-proposal, MEDIUM, a folded note's wait could order a `set-deps` cycle: fixed.
- fix-proposal, LOW, a later-released task could already wait on the new task: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
