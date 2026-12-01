---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The drop before top.Add is as proposed. The proposed test row (an unregistered entry account) was not made: ResolveWorktreeAccount drops the row before it refuses, so that row passes without the fix. The row added stops the create between the add and the resolution instead."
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
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed-differently
    reason: "A task with a local pair is now resolved on takeover, as proposed. A local beam pair is not, against the proposed call for every run: its beam.yaml may be behind origin until the takeover, so a stale number could refuse it, and its next launch resolves it anyway."
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- F1, F3, F11 (`internal/adoptcli`): the pairs-loop refusal names the re-run of `lym adopt`.
  A taken-over task is resolved afresh whether or not its pair was local.
  Rows for both refusal sites and for the takeover resolution.
- F2 (`internal/battencli`): `dropWorktreeAccountRow`, wired as `battenCLI.dropAccountRow`, runs before `top.Add`.
- F4 (`internal/pairteardown/teardown_test.go`): `TestRemovePair_DropsTheRemovedPairsAccountRow`, tier 0 over the fake substrates.
- F5 (`internal/boardcli/accountlisting_integration_test.go`): `TestListedAccountCells`.
- F6: new `dobbyengine.Deps.TickStarts` seam; `beamcli`'s `tickBoard` reads the board once per tick for `LandNotice` and `RunWatch.Level`.
  `DobbyTasks` runs after both in a tick, so its reading could not be reused.
- F7: each entry table has an Account column; the `account:` entry-cell line and the unused `accountKey` constant are gone.
  An open plain project keeps its facts line.
- F8: the change description's blast radius is `runs`. The description also follows F2, F6, F7, F10 and F11, and validates.
- F9: `Account: unread` in `readTaskSettings`.
- F10: `AccountBeamAbsentError.TaskIsBeam` picks the beam.yaml way forward; the account doc and the pattern background say the same.
- F12: the retired-keys paragraph is gone.
- F13: the four named sites, plus `dobbyengine/loop.go`, `dobbyengine/template.yaml` and `configcli/hubwide.go`, which described the lookup the same way.
- F14: `TestNewTask_PlainProjectRunSettings`.
- F15: `TestBeamModes_AnAccountReachingAnAbsentBeamIsNotRead`.
  It also asserts the log lines, since the value is unread with or without the branch.
- F16: the background's summary line is the `PATTERN.md` entry text.

- Gate findings: five doc comments added this round wrapped mid-sentence (`adoptcli/foreground.go`, `battencli/accountpick.go`,
  `beamcli/dobbydeps_integration_test.go`, `boardengine/beammodes_test.go`, `boardengine/task_test.go`).
  Each is rewritten with one sentence per line, in one commit of its own; no code changed.

Gate: `lym gate test --tier 1` over every changed package passed after the self-check fixes (10694 passed, 0 failed, 18 skipped).
After the comment rewrite it passed over `adoptcli`, `battencli`, `beamcli` and `boardengine` (2906 passed, 0 failed, 0 skipped).

## Red checks

Each failed with its code broken, and the tree was restored to the committed text afterwards.

- `TestAdopt/ARefusedAccountOfAnAddedPairEndsNamingTheRerun`: pairs-loop refusal ignored; no error returned.
- `TestAdopt/ARefusedAccountOfAMovedRunStopsBeforeItsTakeover`: takeover resolution removed; no error returned.
- `TestAdopt/ATakenOverTasksLocalPairHasItsAccountPickedAndALocalBeamPairAndRootNone`: local beam pair resolved too.
  Its earlier form failed with the takeover resolution removed.
- `TestAdopt/ARunWhosePriorOwnerIsThisMachineIsNotMoved`: resolution moved ahead of the moved-run check.
- `TestResolveWorktreeAccount_WritesOrRefusesTheRow`: drop before the add removed; the stale `default` row stayed.
- `TestRemovePair_DropsTheRemovedPairsAccountRow`: `dropAccountRow` call removed; the row stayed.
- `TestListedAccountCells`: inherited mark and the task-kind check broken; cells mismatched.
- `TestRenderToDisk_ShowsTheAccounts`: account cell emptied (three cell rows failed); column header removed (header row failed).
- `TestLookupAccount`, beam-head row: `TaskIsBeam` forced false; the entry way forward was named.
- `TestNewTask_PlainProjectRunSettings`: `checkProjectRunSettings` call removed; the three refusal rows failed.
- `TestBeamModes_AnAccountReachingAnAbsentBeamIsNotRead`: absent-beam branch disabled; the log held the warning.
- `TestTickStartsRunsBeforeATickReadsARunsSettings`: the engine's call disabled.
- `TestHubDobbyDeps_RunSettingsReadTheBoardOncePerTick`: `TickStarts` wired to a no-op.

## Loosened checks

Two commits carry a `Loosened-Check` trailer, both on the adopt row for a takeover over a local pair.

## Self-check

- fix-code-correctness, LOW, no test pins the per-tick drop of the board reading: fixed.
- fix-code-correctness, note, autonomy still reads the board per run: deferred (below).
- fix-consistency, LOW, Account-column lines split the Settings paragraph in `boardengine/doc.go`: fixed.
- fix-consistency, LOW, `PickAccount` texts describe only a worktree being made: fixed.
- fix-consistency, LOW, "worktree up" wording twins: fixed-differently; the comments are reworded, `PATTERN-landing.md` is deferred (below).
- fix-proposal, LOW, `PickAccount` and `accountpick.go` comments: fixed (same change as above).
- fix-proposal, LOW, a local beam pair is resolved before the takeover brings it up to origin: fixed.
  That the takeover changes `beam.yaml` was not verified in `TakeOver`'s code; leaving the beam to its launch holds either way.
- fix-affected-set, MEDIUM, autonomy reads still read the board per run in a tick: deferred (below).
- fix-affected-set, LOW, "worktree up" wording twins: fixed-differently, as above.

## Disputed

None.

## Deferred

- Autonomy's per-run board reads (self-check).
  `runAutonomyStamps.readLevel` goes through `hubgeom.AutonomyWithRefusal`, which reads the board on each call, from `Runs`, `RunsOf`, the severe step and each mail stamp.
  Reusing the tick's reading would change what the stamps and `Autonomy` document, a level read when the mail is built.
  The level also decides whether the orch asks the operator, so trading its freshness for one read per tick is the parent's call.
  The review's F6 named only `LandNotice` and `RunWatch.Level`.
- `pattern/PATTERN-landing.md:43` still says the lookup reads from the landing run's worktree up.
  It is a rule text of a pattern this task declares no change to.

## Rulings

None.
