---
dispositions:
  - id: F21
    disposition: fixed
  - id: F22
    disposition: fixed
  - id: F23
    disposition: fixed
  - id: F24
    disposition: ruling
    reason: "The parent's added entry 'Workspace file assertions live in ideengine tests' moves every workspace-file and failing-builder assertion to internal/ideengine over the real builder; card 2 is rewritten to carry it out."
  - id: F25
    disposition: fixed-differently
    reason: "Under F24's ruling no fabric test installs a builder, so the echo-builder branch of the fix (dropping t.Parallel and installing in TestAnchorChange) does not apply. TestAnchorChange's subtest drops its file read and the assertion moves to internal/ideengine's TestFabricVerbsRegenerateHubWorkspace as AnchorChangeListsThePairAtItsNewAnchor, which reads the file the anchor change wrote under the real builder."
---

# Plan round 2: fixer report

## Changes

- **F21** (cards 8 and 11).
  Card 8:
  - `AddVerdict` returns the stop kinds, the result, and every error value a read kept in the facts, unchanged. Their type and wrapping hold, which `fabriccli`'s `errors.As` on `*ErrRemoteLeftover` relies on.
  - A failed `FieldAddOriginRecord` read stays in the facts and is never returned to `runRule`. `AddRule` answers it with `AddRollback`, and `runAdd` returns `read adopted origin record: %w`.
  - The rollback key now includes that read.
  - New `TestAddFlow` rows cover the read's rollback and the kept value coming back unchanged. A new `TestAddRollback` row covers the read.
  - The `addFailAfterWarpHook` paragraph is gone, since card 2 now deletes the hook.

  Card 11:
  - A refusal, a stop, a failed read or a failed action after the hub's creation all answer `ActionHubTeardown`.
  - A read after the hub's creation keeps its error in the facts.
  - The teardown's cause is never nil. It is the kept action error, the refusal, the read's error, or the stop's error mapped through `CloneVerdict`'s mapping. Each source is named.
  - New `TestCloneFlow` rows cover a failed read (`FieldCloneCode`) and a stop (the stale marker) after the hub's creation.
- **F22** (card 2).
  - Added `checkTaskSlugOpensBareFolder` and `checkBeamWithoutReadableOriginOpensBareFolder` to the Edit list.
  - Replaced the hand count with the search `grep -n 'HubWorkspacePath\|BeamWorkspacePath' internal/ideengine/*_test.go`, excluding `resetPrimeEditorState`. The search's hits at this commit are listed.
  - One unverified item is settled from the code: `seed` returns before the regeneration for a pair that is no beam (`internal/ideengine/spawn.go:132-136`), so the task check fails once that return goes. The beam check stays unverified.
- **F23** (card 3).
  - `WorktreeSeamRecorder` is a recording wrapper over a new kit interface, `fabrickit.WorktreeSeam` (`Made` and `TookIn`). It has no refusal of its own.
  - The new `fabriccli` test wraps the real `heddleengine.Seam{}` and makes the seam fail through heddle's state.
  - In `fabricengine`'s tests, `fakeWorktreeSeam`, `hear` and `failWithin` moved from Delete to Edit, cut down to the refusal, and serve as the inner seam.
  - The card states what is still unverified, names heddle's own `Made` failure case, and notes that the pull row must commit a change to a path a target re-renders from.
- **F24**: carried out under the ruling; see Rulings.
- **F25**: the assertion moves to `internal/ideengine` (see the frontmatter reason). The card names `wireAtTarget` as the regeneration the moved test covers.

Card 9 and the overview now point at the moved `TestFabricVerbsRegenerateHubWorkspace` and the ruling.
`lym loom validate-plan` reports `ok: true`. Its one informational finding is about card 10, which no fix touched.

No code or test file changed, so no test was red-checked: the plan cards are the whole change set.

## Self-check

- fix-consistency, LOW, card 11 names the engine's `adoptRecordedAnchor`: fixed (now card 10's `AdoptRecordedAnchor`).
- fix-consistency, LOW, card 11 takes a stop's error from the facts although they hold a kind: fixed (`cloneSteps` maps the kind through `CloneVerdict`'s mapping).
- fix-consistency, LOW, card 2's ideengine tests of fabric's verbs against the acceptance criterion: fixed (Intent says the parent's entry places them, and the change description says so).
- fix-claims, MEDIUM, card 2's reset clone with no builder names `.vscode/`, not the two files: fixed.
- fix-claims, LOW, cards 8 and 11 say `runRule` returns every read error at once: fixed ("a read error that is not a transport failure").
- fix-affected-set, MEDIUM, `PlacesAReanchoredBeamAtItsOwnAnchorFromAnyWorktree`'s unchanged-bytes assertion was routed to `HubWorkspaceFilesForTest`: fixed (it moves to `TestRegenerateHubWorkspace_WritesTheBuiltFiles`).
- fix-affected-set, LOW, `GivesABeamMadeByMarkBeamItsFileOnTheNextRegeneration`'s absent-file check: fixed (the subtest moves whole to `internal/ideengine`).
- fix-proposal, MEDIUM, `TestCloneReset_CountsTheEditorFilesAsLyms` ran the passing branch first, and its reset destroys the fixture: fixed (the nil-builder refusal now runs first).
- fix-proposal, MEDIUM, `TestAddFlow`'s `errors.As` on `*ErrRemoteLeftover` cannot be built in `fabriccore_test`: fixed (the row uses `errors.Is` on a plain value; the kept `add_remoteleftover_integration_test.go` family holds the type's identity).
- fix-proposal, LOW, the moved no-file assertions are trivial on hubs built before the install: disputed (`premise false`).
  The builder is installed while the verb runs, so a refusal that wrongly regenerates writes the file and the assertion fails.
  `removeWorkspaceFile` tolerates an absent file (`internal/fabricengine/hubworkspace_integration_test.go:154`).
- fix-proposal, LOW, card 3 gives no fallback if no heddle state fails the seam: fixed (the failing-seam halves become a named bound and the healthy halves move).

## Disputed

None.

## Deferred

None.

## Rulings

- **F24.** The ruling, the parent's added entry "Workspace file assertions live in ideengine tests", asks for two things. First, card 2 moves every assertion on a written, removed or recorded workspace file, and on a failing builder, to `internal/ideengine` tests over the real `ideengine.Workspace`, provoking failures through the settings files that builder reads. Second, fabric keeps `HubWorkspaceFilesForTest` and the nil-builder case.
  Changes to card 2:
  - `installEchoWorkspaceBuilder` and `TestHubWork_CountsTheBuildersWrittenPathsAsLyms` are gone, and no fabric test sets a builder.
  - The layout subtests read `HubWorkspaceFilesForTest`, and a nil-builder subtest is added.
  - `TestVerbsRegenerateHubWorkspace` moves to `internal/ideengine` as `TestFabricVerbsRegenerateHubWorkspace`.
    - Its add-failure subtest now fails the add through a refusing pre-commit hook and asserts `commit parent branch record: `.
    - It gains the anchor-change subtest.
  - The write and failure subtests move to a new test, `TestRegenerateHubWorkspace_WritesTheBuiltFiles`.
  - `lymWrittenInPrime`'s two branches move to a new test, `TestCloneReset_CountsTheEditorFilesAsLyms`.
  - `addFailAfterWarpHook` and `SetAddFailAfterWarpHookForTest` are deleted, since their only caller moved out of fabric's test binary.
  - `FailsWhenTheLockStaysHeldAndWritesNoFile` drops its no-file assertion, which its commit records as a `Loosened-Check` line.
  - The card names one unverified bound: no settings state may make `Build` fail once `Check` passed.

  Card 8 follows the moved subtest. The overview and card 9 now name the moved test.
  Nothing was left undone, and I sent no message to the parent.
