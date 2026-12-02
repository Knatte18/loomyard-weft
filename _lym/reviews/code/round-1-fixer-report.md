---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed row labels [bug, enhancement] on the note idea fail the board's one-type-label validation before the guard runs, so the row never reached the type-label check; the row labels the note [enhancement], a swap that adds a type label and reaches the check."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed-differently
    reason: "The proposed line forbade only `lym board intake start`, which lifted the orch's ban on the other intake verbs that put issue bodies in its context; the line now says the orch runs `lym board intake start` and no other intake verb, and never starts it on its own."
---

F3 is `decision`-class and went to the parent; this report leaves it out.

## What changed

Commits, in order:

- F1, F2, F8, F9 (one group, they share files): `internal/intakeagent` gained `IsStrand` and `BoardListing` (`guard.go`) and a concrete `Shuttle` over a `*shuttleengine.Runner` and `shuttleengine.ReedOps` (`shuttle.go`), replacing the `Shuttle` interface.
  `hubgeom.IntakeRecordPath` is new.
  `boardcli` calls the shared helpers and builds the shuttle with `newIntakeShuttle`; its `isIntakeStrand`, `readIntakeListing` and `intakeShuttle` are gone.
  `retrocli.openBoard` fills `IntakeListing` for an intake strand.
  The `shuttleFake` and `recordShuttle` fakes are deleted; both test files run a real runner over the shuttlefake kit's engine and reed.
  `shuttlefake.Reed` gained an optional `Shortname`, since its bare role name (`intake`) is no agent name a board accepts.
  The test runner registers its fake engine as `claude`, the engine the seeded stencils hold an edit-directive copy for.
  The F9 fragments `"into"`, `"completed":true`, `imported as a new note instead` and `Its last line is `done`.` are dropped; the three filled markers stay.
  The F8 import check is in the `UnwritableRecord` subtest.
  A later commit gives that subtest's issue 2 a type label, so only the verdict write can refuse its import.
- F4, F7: `TypeLabelAddOnANote` row and a `NewNoteWithPlacementFields` row; `judgeIntakeAdd` refuses project, lane, order, recipe, priority, front and discussed.
- F5: a `TestFabricReplay` row for `addEntry`'s outsider-mark carry onto origin's entry.
- F6, F10, F11, F12: the stencil line, the `githubclient` doc, the ly:board skill Intake section and the orch-role line.
- Self-check follow-ups: `lym retro` from the intake strand is pinned by `TestRetro_FilesNothingFromTheIntakeAgentsStrand` (tier 1); the retro package doc names the bound; `resolveIntakeGeometry` takes the record path from `hubgeom.IntakeRecordPath`; `docs/overview.md` names the login read.

Red-checks, each by breaking the covered line, running the test through `lym gate test`, and restoring:

- `TestIntakeStrandGuard/TypeLabelAddOnANote`: with the type-label check disabled the write was refused by the later labels check, without the `"kind":"note"` way forward, so the row failed.
- `TestIntakeStrandGuard/NewNoteWithPlacementFields`: with the `Priority` clause removed the write passed, so the row failed.
- `TestFabricReplay/ACommitThatAddsAnEntryOriginAddedTooCarriesTheOutsiderMark`: with the carry disabled `Apply().Empty` was true, so the row failed.
- `TestStart_LaunchesTheAgentAndRecordsIt`: with the launch spec's role changed, the strand name and the spec assertion failed.
- `TestStart_RefusesWhileTheRecordNamesALiveStrand/LiveStrandRefuses`: with `StrandLive` never matching, the second start launched and returned no error.
- `TestConclude_StopsReadsAndClears`: with the deadline's time limit removed and the stop call removed, the deadline and removed-strand assertions failed in every row.
- `TestIntakeList_FromTheStrandShowsOnlyItsListingOnceVerdictsAreRecorded/UnwritableRecord`: with only the import's verdict-write refusal disabled, the import exited 0 and the subtest failed.
  An earlier run passed with that break, because issue 2 had no type label and the import was refused for that; the label fixed it.
- `TestRetro_FilesNothingFromTheIntakeAgentsStrand` (tier 1): with `cfg.IntakeListing` unset in `openBoard`, retro exited 0 and filed the task, so the test failed.
- Not red-checked: the F9 prompt fragments (a removal of assertions), and the stencil, skill, doc and orch-role text changes, which carry no test.

A gate finding then flagged comment lines that wrapped at a column or reached 120 characters.
The fix is a comment-only commit that breaks each at sentence boundaries, in `intakestrand_test.go`, `agent_test.go`, `fileretro_integration_test.go`, `githubclient/doc.go` and `hubgeom/dobbygeom.go`.

The final run before that, `lym gate test --upto 1` over `internal/retrocli`, `internal/intakeagent`, `internal/boardcli`, `internal/boardengine`, `internal/hubgeom` and `internal/testkit/shuttlefake`, passed with no failure.

Loosened checks, recorded as trailers on the F1, F2, F8, F9 commit:

- `TestConclude_StopsReadsAndClears` no longer asserts a deadline moved later by a usage-limit wait.
- `TestStart_LaunchesTheAgentAndRecordsIt` no longer asserts four stencil-prose fragments.

## Self-check

- fix-code-correctness: no findings; two LOW notes below the rubric.
  - LOW: no regression test for retro's intake wiring. Fixed: `TestRetro_FilesNothingFromTheIntakeAgentsStrand`.
  - LOW: `resolveIntakeGeometry` duplicated the record path join. Fixed: it takes the path from `hubgeom.IntakeRecordPath`.
- fix-consistency:
  - LOW: `docs/overview.md` still said the `githubclient` package is auth only. Fixed.
  - LOW: the retro package doc omitted the intake bound. Fixed.
- fix-proposal:
  - MEDIUM: the F12 line lifted the ban on the other intake verbs. Fixed differently, as F12 above.
- fix-affected-set: no findings.

All four forks returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this round.
