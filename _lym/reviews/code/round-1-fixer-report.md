---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed text says every named step is refused unless the hub is a listed sandbox, but cloning a hub stays refused. The warning and docs limit the exception to writing hub-wide config and creating tasks."
  - id: F2
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Code review round 1: fixer report

## Changes

- **F1** (`185dbefb3`): the steps warning renders `creel.sandbox_hubs` through `creelconfig.KeyName`; `boardengine` imports `creelconfig` with no cycle.
  The header of `outsidesteps.go`, `boardengine/doc.go`, `boardcli/doc.go` and the board skill state the same exception.
  The step patterns and the hardener exemption are unchanged.
  Proposed change not made: the unqualified "unless" wording, which would also cover cloning.
- **F2** (`61dc67e30`): the five stencil rules apply to the run's own hub and to any hub its own hub does not list.
- **F5** (`07e88d91a`, `e762262b5`): `RunMayWrite` permits a listed shortname only at the path the machine record holds for it.
  An unrecorded clone gets an error naming the recorded path (see Self-check).
  On the finding's unverified point: the record stores the daemon's `--hub-path`, and the callers pass `Location.HubPath`, which `gitWorktreeRoot` resolves through symlinks.
  I read the daemon's spawn and record writer, not every origin of the path handed to the spawn.
- **F6** (`5b9b86ecd`): both refusals end with one way forward after the cause.
- **F7** (`51bd339f9`): the module map has the `internal/sandboxhub/` row and names the sandbox list on the `creelconfig` row.

## Red checks (tier 0)

- `TestStepsWarningNamesTheStepsATaskBodyAsksOfItsRun`: with the exception clause broken, the rows that expect a warning failed on the warning text.
- `TestFileRaddle/APartWhoseBodyNamesARefusedStepWarns`: failed the same way.
- `TestRunMayWrite/SecondCloneOfAListedSandbox`: with the path comparison disabled, it got `true, <nil>` and failed.
- `TestRunMayWrite/ListedSandboxTheRecordLacks`: added with F5; not red-checked on its own, since a disabled path comparison still returns the lookup error.

The final gate on `sandboxhub`, `boardengine`, `boardcli`, `configcli` and `contracts/stencils` passed, and `lym loom lint-comments` passed.

## Self-check

- fix-code-correctness, LOW, second-clone refusal offers a way forward that changes nothing: fixed (`e762262b5`).
- fix-code-consistency, LOW, the discussion rules refuse a task on a listed sandbox's board: fixed (`9c3af069d`).
- fix-code-consistency, LOW, second-clone refusal: fixed (same as the correctness finding).
- fix-proposal, MEDIUM, second-clone refusal: fixed as proposed (`e762262b5`).
  Both refusals now read "cannot be settled" where they read "does not read", since a mismatched path is no read failure.
- Not changed: fix-proposal noted outside its lens that the `creelconfig` row of `docs/overview.md` calls the trusted hubs "shortnames" where the key lists repository names.
  That wording predates this change.

## Disputed

None.

## Deferred

None.

## Rulings

None.
