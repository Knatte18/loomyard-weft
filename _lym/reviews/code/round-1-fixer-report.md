---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposed nesting, DiscardOutput around OrElse(cd, ExitSuccess), would in the posix dialect redirect only the exit and leave the cd's own output. The line is OrElse(DiscardOutput(cd), ExitSuccess) instead, pinned literally for both dialects. The worktree name is in the success message as proposed."
  - id: F8
    disposition: fixed-differently
    reason: "The level is read back through hubgeom.AutonomyWithRefusal, not the proposed worktreeAutonomy: that read answered off for a failed read, so a failure was reported as a local override, and passed as success when the level set was off. A failed read-back is now its own error. The override error and its unset command are as proposed."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "The finding left unverified whether AutonomyWithRefusal warns through the same episode set; it does (both go through autonomyReadFailed in internal/hubgeom/autonomy.go). The bar therefore reads through a new hubgeom.AutonomyQuietly, which logs a failed read at Debug alone, and prints nothing when the read fails."
  - id: F11
    disposition: fixed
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

- **F1** (`04997584e`, `60f77b81e`, `985534439`).
  The hand-written tmux answers left the tier-0 rows the finding names.
  - Pure parts over parsed values, table-tested at tier 0: `SessionStrands` over `[]serverPane`, `planShellWindowMoves`, `relevantWindow`,
    and the new `planSessionNameChecks`, `parseFollowPanes` with `followTargetWindow`, and `clientsAtAnotherSize`.
    The finding's unverified "no such pure function exists" was false for the first three.
  - Real-server steps or restored tier-2 tests for what tmux answers: server listing flags, strand-window resolution (the family restored as rows),
    shell-window moves, name repair and the watch loop's waits, generation adoption (restored), follow selection, attach selection and its warning,
    and the op lock's stamp re-pin.
  - Rows that inject a failure stay on the fake. `tmuxrec` recordings were not used.
- **F2** (`1954c31aa`). Both unreadable-state checks require `unreadable`, `reed.json` and `lym reed down` again, and the wrong pointer comment is gone.
  The description's list names the dropped backward switch step and no longer lists the cold-add wording.
- **F3** (`2d5994a3e`). New tier-1 `TestStepAutonomy_WritesTheLevelOfTheBeamItRunsIn`; `stepAutonomy` takes the binary resolver as a parameter,
  and the test passes the built binary.
- **F4** (`2d5994a3e`). Literal posix and pwsh rows for both autonomy lines, and an unresolvable row for each.
- **F7, F8, F9, F10** (`2d5994a3e`, `0a92a3ee7`). A failed directory change ends the click line; the level is read back after the write;
  a lock under the anchor's never-tracked lock directory spans the step; the bar reads quietly.
  No test drives the lock, the quiet read or the failed read-back.
- **F11** (`e57c66cf7`), **F12** (`b2b0718e3`), **F16** (`db08bfc24`). Wording as proposed.
- **F13** (`fbdffc4c7`). All four recordings written again from real tmux. The command needed `--host local` to write on this machine.
- **F6, F14, F15** (`_lym/landing/summary.md`, validated). Check run on `fbdffc4c7`: `reedengine` 49.2 s, `reedcli` 37.8 s, both passing.
  No rerun was taken on either side: the run logs under `.lym/gate` show three runs per package and side.
  The later commits of this round change `reedengine` test assertions, the autonomy step and a test file header, and no new timing was taken after them.
  The two `package_budget_exempt` rows are named for removal, and the blast radius is `beam`.
  The description's test bullets and autonomy bullet follow the changes above.
- **Comment repair** (`d3bb14c7d`). The gate that ran after this round's fixes refused comment lines the round had added,
  wrapped inside a sentence or 120 characters or longer, and ran no test.
  Each listed comment now breaks at sentence boundaries or is rewritten as shorter sentences; no code or assertion changed.
  Tiers 0 to 2 of `internal/beamcli`, `internal/hubgeom` and `internal/reedengine` pass on the repaired tree.
  No fork saw this commit.

No commit carries a `Loosened-Check:` trailer: F1's assertions moved to pure rows or real-server steps.

### Red checks

Each break was made in the production code, the test run through the gate at its tier, seen to fail, and restored before any commit of the break's file;
the tree matched its intended text afterwards.

| Test | Break | Failure |
|---|---|---|
| `TestServerPanes_SessionStrandsJudgesStrandsInTheirWindowAndIncarnation`, `TestListServerPanes_ReadsEachStrandsLivenessFromOneListing` | the strands marker ignored | liveness mismatch |
| `TestStrandWindowTarget_RealTmux` | the marker never matched; separately, the recorded pane ids ignored | the marked-window row, then the shell-window-wins row among others, resolved the wrong target |
| `TestPlanShellWindowMoves` | the last bound pane not kept | a sole bound pane moved |
| `TestListReconcilePanesLocked_MovesShellWindowStrands` | a failed first listing swallowed | no error where one was wanted |
| `TestListReconcilePanesLocked_BreaksAStrandOutOfTheShellWindowOnRealTmux` | moves run with no shell window | `break-pane` issued |
| `TestPlanSessionNameChecks` | dead panes not skipped | dead and absent panes checked |
| `TestRepairNames_OnRealPanes` | the idle check ignored | a busy pane was typed into |
| `TestWatchNames_RepairedAnswerChoosesTheNextWait` | the repaired answer ignored | the last wait stayed at the ceiling |
| `TestAdoptPaneGenerationLocked_ReadsTheStampsOfRealSessions` | a same-named session treated as the same incarnation | bindings kept |
| `TestFollowTargetWindow` | dead panes not skipped | the dead window chosen |
| `TestFollowSessionVia` | an error text changed | the error lacked the session |
| `TestFollow_RealTmux`, step `FollowSessionTakesASessionNameWithASpaceAndAHash` | no select for a name with a space (a first break, splitting the name in the listing target, did not fail the step) | the current window did not move |
| `TestAttachArgv_SelectsTheRelevantWindow`, `TestAttachArgv_RealTmux` | the follow state ignored beside another client | a selection appended |
| `TestAttachArgv_RealTmux`, the warning step | the client name dropped from the warning | the warning lacked the client |
| `TestAttachArgv_MultiClientWarning` | the selection kept under follow off | a selection appended |
| `TestClientsAtAnotherSize` | the unknown-size guard removed | a client returned with no told size |
| `TestRelevantWindow` | the first live window kept | the older agent chosen |
| `TestBindings_AltLeftRightRunTheSwitchCommandWithTheToldPaths` | the re-pin never run; separately, an extra stamp read and write | no re-pin; the read and write counts off |
| `TestSmokeWarmPath`, `TestSmokeColdStart` | the loader's teardown verb changed | both lacked `lym reed down` |
| `TestComposeSwitchCommand` | the cd fallback removed, both warn texts and the state flag changed (the click warn needed a second break, the first still containing the wanted text) | click, state and both unresolvable rows failed |
| `TestStepAutonomy_WritesTheLevelOfTheBeamItRunsIn` | the child set off whatever the next level | the first step failed; the override half had no break of its own |

## Self-check

- fix-code-correctness, MEDIUM: the step's lock sat at the worktree root, which a subdirectory-anchored hub does not exclude. Fixed as proposed (`0a92a3ee7`).
- fix-consistency, LOW: the description still said the bar reads through `hubgeom.Autonomy`. Fixed as proposed.
- fix-consistency, LOW (same defect as the fix-proposal finding): a failed read-back was blamed on a local override. Fixed as proposed (`0a92a3ee7`), recorded under F8.
- fix-proposal, LOW: the same defect. Fixed as proposed, through `hubgeom.AutonomyWithRefusal`.
- fix-consistency, LOW: the `attach_test.go` header claimed every case drives the attach builder. Fixed as proposed (`60f77b81e`).
- fix-affected-set: no findings.

After the fork pass, two assertions were added that no fork saw: the warning's client name (`60f77b81e`) and the stamp read and write counts (`985534439`).
Each had been dropped when its row moved.

## Disputed

## Deferred

## Rulings
