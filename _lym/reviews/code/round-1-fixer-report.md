---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The premise holds, but the proposed per-pass slug carried on a context needs a context parameter through pauserecord.Network and Admit and every caller in gitexec, githubclient, gitrepo and fabricengine, a redesign beyond the finding's site. Own change: an in-process pass no longer calls pauserecord.SetGateSlug, so passes stop rewriting the one gate's slug, and the gate keeps the slug the dobby installed. The gap that remains is that a pause scoped to one run does not hold that run's in-process pass; the change description's open risks now name it. The proposed two-passes test row is not added, since the gate is a process global and no seam installs one per pass."
  - id: F2
    disposition: fixed
    reason: "The bootstrap child at wire.go now starts with exec.CommandContext on the pass's context, and a WaitDelay bounds the wait on its output pipe after the kill. The second option, ChildRecord registration with an end_test row, was not taken."
  - id: F3
    disposition: fixed
    reason: "The review's alternative: driverStep of an in-process pass reads the cancel lock when a step fails and ends the pass's context, so the driver returns on its ended context. TestBattenDriverDeps asserts it."
  - id: F5
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "Rows added for DriveVerb releasing the lock on a panic, the driver's return on an ended context, and the binary-replaced hold with the owed exit. Not added: a test of RunPassInProcess turning a panic into exit 2 and removing its record, since battencli has no seam to drive it without a hub fixture that runs the whole verb, and a CheckBinary assertion under the hold, since CheckBinary is called by the loop and not by the tick the passes harness drives."
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
---

# Fixer-report, round 1

F4 and F6 are `decision`-class findings held by the parent, so this report leaves them out.

## Changes

- `battencli: fix F1, F2, F3` (ac112f981):
  - `internal/battencli/inprocess.go` gains `setGateSlug`, which `wire` calls in place of `pauserecord.SetGateSlug`, and skips an in-process pass.
  - `endPassOnCancel` reads the cancel lock and ends the pass's context; the cancel watch and `driverStep` share it.
  - `driverStep` calls it when a step of an in-process pass fails; the old body is `runStep`.
  - The bootstrap child starts under `exec.CommandContext`.
  - `driverdeps_test.go` extends `TestBattenDriverDeps` with a failed step under a free and a held cancel lock.
- `fabriccli: fix F5` (0f56b4706): `inProcessPassOf` finds an in-process batten record of a dobby pid, and `dobbyPassInFlight` counts it before it looks for child processes.
  The doc comment names the window before a pass registers.
  `TestInProcessPassOf` has four rows.
- `dobbyengine: fix F9, F10` (80e5d3623):
  - `spawn` keeps the exit of a run whose pass a replaced binary holds, in `heldExits`, and `triggerFor` reads it until the run is given its pass.
  - A row in `TestDrivePasses_ExitHandling` covers the hold and the owed pass after it lifts.
  - A row in `TestGoDriver_Settle` covers a step that fails once the driver's context ended.
  - A row in `TestDriveVerb` covers a run that panics.
- `beamcli: fix F11` (8d6f85ce2): `passErrorText` takes the exit code instead of a wait error, and names a non-zero exit that printed nothing.
- `pattern: fix F13` (aad529dd3): the dobby loop's wake bullet says the end of a pass it runs.
- `battencli: fix F2` (4ac6faa49): `cmd.WaitDelay` on the bootstrap child, from the self-check.
- `beamcli: fix F13` (508b73242): the comments of `dobbydeps.go` that still said the dobby spawns a pass, from the self-check.
- `_lym/landing/summary.md`, not committed since it is a run record (`lym loom validate-description` passes):
  - F7: the door is one-way.
  - F8: the account names the unrun `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` and its command.
  - F12: the per-pass low end is 287 MiB, and the derived total is nine passes at about 294 MiB plus the dobby's 361 MiB, about 3.0 GiB.
    The only recorded `ps` reading is note E3's, so 287 follows it.
  - F1, F2 and F3: the open risks name the unscoped gate slug, the unsignalled descendants and the residual race.

Red-checks, each run with `lym gate test` after breaking the code the test covers, and each shown failing:

- `TestBattenDriverDeps` failed with `endPassOnCancel` not called from `driverStep`.
- `TestDriveVerb` row "a run that panics leaves the lock free and lets the panic through" failed with the deferred release removed.
- `TestGoDriver_Settle` row "a step that fails once the driver's context ended settles nothing and hands nothing back" failed with the context check removed.
- `TestDrivePasses_ExitHandling` row "a replaced binary holds every pass, and the exit that called for a run's next pass stands until the hold lifts" failed with `heldExits` not stored.
- `TestPassErrorText` row "NoOutputOnANonZeroExitNamesTheCode" failed with the fallback removed.
- `TestInProcessPassOf` row "a batten record of a process of its own does not count" failed with the `InProcess` condition removed.

Every break was restored and `git diff` showed none left.
The gate, `lym gate test --guards` over `internal/battencli`, `internal/beamcli`, `internal/dobbyengine`, `internal/fabriccli` and `internal/sheddriver`, passed before the commits; the self-check changes passed it over `internal/battencli` and `internal/beamcli`.

## Self-check

- fix-code-correctness, MEDIUM: `Run` can block on the output pipe after the kill, so the lock stays held; fixed with my own change, `cmd.WaitDelay` (4ac6faa49).
- fix-code-correctness, LOW: a hand pass's bootstrap child now also ends with its context; disputed, since the finding calls it probably intended and an interrupted hand pass should end its child.
- fix-code-consistency, MEDIUM: other writers of the gate, `SetGateExemptAll`, unguarded for an in-process pass; disputed, premise false: `internal/loomcli/pusher.go:153`, `internal/fabricengine/remoteteardown.go:623` and `internal/battencli/cancelcmd.go:223` run in the pusher, teardown-child and cancel verbs, each its own process (`internal/fabriccli/teardownchild.go:75`).
- fix-code-consistency, LOW: other `exec.Command` sites left context-free; disputed, premise false: `internal/shedverbs/loopkeeper.go:47`, `internal/shedverbs/loopwait.go:160` and `internal/battencli/cli.go:709` start detached children with `Start`, never `Run`, so none blocks a pass.
- fix-code-consistency, LOW: stale "pass it spawns" comments in `internal/beamcli/dobbydeps.go`; fixed as proposed (508b73242).
- fix-proposal, LOW: F12's 287 copied from the note and not re-read from `ps`; disputed, premise false: no earlier `ps` reading survives to re-read, and the summary and note now agree.
- fix-proposal, LOW: the change description's cancel bullet is stale; fixed as proposed.
- fix-proposal, LOW: the residual race of a cancel taking its lock just after the failed step's read; fixed as proposed, by naming it in the open risks.
- fix-proposal, LOW: SIGKILL of the bootstrap child leaves its unregistered descendants; fixed as proposed, by naming it in the open risks.
- No fork returned no report.

## Disputed

- fix-code-correctness LOW, the hand pass's bootstrap child: ground `premise false`; the finding names no defect and calls the change probably intended; evidence `internal/battencli/wire.go` (the `Spawn` seam).
- fix-code-consistency MEDIUM, `SetGateExemptAll` writers: ground `premise false`; evidence `internal/fabriccli/teardownchild.go:75`, `internal/loomcli/pusher.go:153`, `internal/battencli/cancelcmd.go:223`.
- fix-code-consistency LOW, `exec.Command` sites: ground `premise false`; evidence `internal/shedverbs/loopkeeper.go:47`, `internal/shedverbs/loopwait.go:160`, `internal/battencli/cli.go:709`.
- fix-proposal LOW, F12's low end: ground `premise false`; evidence `_lym/landing/summary.md` Figures and note E3.

These are self-check findings, not review findings, so the frontmatter lists none.

## Deferred

Nothing deferred.

## Handed to the parent

Nothing handed over.
F1's remaining gap, a run-scoped pause not holding that run's in-process pass, needs the slug carried on every network call's context; the parent decides whether to build that.

## Rulings

No ruling reached this round.
