---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Made the proposed change: driverWorktree over hubgeom.DriverOf picks the dobby that liveness, geometry, start and startWay act on, and parent stays for the owner check and the landing-hold check. Two departures. First, the owned-elsewhere refusal now names `lym adopt <driver>` (or `lym adopt root`) instead of `lym adopt <parent>`. For a root-driven parent, `lym adopt <parent>` would make the beam self-driven, the defect F4 names. Second, no test row was added: no test of ensureParentDobby exists in internal/battencli (grep for ensureParentDobby in *_test.go finds none), and the fix asked for a row only if one did."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "StartDobby now brings up landingDobbyWorktree through orchcli.BeamUpWorktree, StopDobby stays a no-op for a root-driven beam, and the comment above Steps names the ready flag's fork refusal, as proposed. One addition from the self-check: for a root-driven beam, StartDobby first reads the driving dobby's liveness and brings nothing up while it is live. Without that, a refused or interrupted landing would start a prime orch the operator had left down, since BeamUp starts each part that is not live. The fact the fix marked unverified holds: bringUpLocation (internal/orchcli/start.go:145) resolves the prime's name to the prime, and BeamUp leaves a live dobby alone."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: deferred
    reason: "This needs a decision from the parent: accept the gap as a recorded follow-up, or order the build. The describer is keyed to the dobby's own beam at every layer. State has one Describe and one LandedSinceDescribe (internal/dobbyengine/state.go:42-45). Deps.PullRequestRecorded, BeamDescribe.Facts and BeamDescribe.Record take no slug (internal/dobbyengine/loop.go:235-240, describe.go:54-70). The landing count appends every counted landing to the one list (internal/dobbyengine/tidy.go:219). The wiring sets all of these only for geom.Slug (internal/beamcli/dobbydeps.go:651-664). Running the step per driven beam means a per-beam state map, slug-taking seams, attributing each landing to its beam, and per-beam draft directories and shuttles. That is a redesign across dobbyengine and beamcli with its own tests, not a change at the finding's site."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
---

# Round 1 fixer-report

## Changes

- **F1** (`internal/battencli/cli.go`, commit 34dbf0b38):
  - Added `driverWorktree`, which reads `hubgeom.DriverOf` and maps "" to the prime's name.
  - `ensureParentDobby` keeps `parent` for the owner and landing-hold checks, and uses the driver for geometry, liveness, start, `startWay` and the adopt way forward.
  - `ensureDobby`'s start seam takes the driver. The docs are updated.
- **F2** (`internal/battencli/wire.go`, 38c88369e): `dobbyReading` resolves through `hubgeom.DriverOf`.
- **F3** (`internal/orchcli/rolerequests.go`, 904ffab96):
  - `releasedRunSettingsAt` hands `hubgeom.DriverOf` to `releasedRunSettings`.
  - A task with no status resolves through `boardengine.DrivingBeam`.
  - The file header and doc comments now speak of the orch that drives the task.
- **F4** (`internal/boardengine/owners.go`, `owners_test.go`, f1a50e68b):
  - `AdoptSubject` returns the slug itself only for a beam that is not an open root-driven beam. The doc is updated.
  - Added two rows to `TestOwnersEffective/AdoptSubject`: a root-driven beam under the prime, and a task under it. Both expect `root`.
  - Red-checked with the old condition `!held || entry.isBeamProject()` restored. Both rows failed: `AdoptSubject("rooted") = ("rooted", <nil>); want ("root", <nil>)` and `AdoptSubject("rootedmember") = ("rooted", <nil>); want ("root", <nil>)`. Then restored, with `git diff` checked.
- **F5, F6** (8b5949b73):
  - `internal/loomcli/pawlwiring.go`:
    - `StartDobby` brings up `landingDobbyWorktree`.
    - New `StartCommand` seam, filled by `landingDobbyStartCommand`, which names `lym beam start root` for the prime and `lym beam start <worktree>` otherwise.
    - Comment above `Steps` on the no-op stop and the ready flag.
  - `internal/pawlengine/deps.go`: new `Deps.StartCommand` field.
  - `internal/pawlengine/beamawait.go`: `NewBeamAwait` requires the seam, and the three notices (interrupted landing, dobby down, refused restart) name `StartCommand()`.
  - Fixtures carry the seam: `pawlengine/world_test.go`, `shedrecipe/fixture_test.go` and `testkit/envkit/envkit.go`.
  - `shedrecipe/entries_pawl.go` `requirePawl` and `beamAwaitEntry` list it.
  - The wire-seam lists in `battencli/wire_seams_test.go` and `loomcli/wiring_seams_test.go` name it as pawl-only.
- **F8** (`internal/adoptcli/foreground.go`, 45796acdd): the standing-move check runs `movedRuns` over a copy of the owners in which each named slug's `RootDriven` is cleared.
- **F9** (`internal/boardengine/ownerplan.go`, 7ba5aaafc):
  - In `settleOwnerWrite`, the claim and root-driven case records a slug when `!OwnedElsewhere(effective, owners.Registry, here)`. `here` falls back to `req.Machine`, as in `planOwnerWrite`.
  - Any other result is added to `lost` with the effective owner.
- **F10** (`internal/adoptcli/cli.go`, `doc.go`, 72876fce9): the `--all` flag help, the long help and the package doc say `--all` names only self-driven beams, and that a root-driven beam moves with root.
  - Gate repair (74efa11d6): the verify gate's `TestCLIForm_EveryCommand` (`cmd/lym/clitree_test.go:414`) refused the adopt long help at 2028 bytes against a 2000-byte cap.
  - The long help now says only "--all names root and every open self-driven beam". The clause that a root-driven beam moves with root stays in `internal/adoptcli/doc.go`.
  - The test passes in tier 1.
- **F11, F12** (`docs/overview.md`, `internal/boardengine/runlock.go`, 15bbed676):
  - The overview line for `lym beam start --all` names self-driven beams.
  - The lock refusal and the overview's decision-add line name "the orch that drives the beam".

The gate passed on battencli, orchcli, boardengine, loomcli, pawlengine, shedrecipe and adoptcli: 5781 passed, 0 failed. `go vet` is clean on every changed package, envkit included. `lym loom lint-comments` against the merge base is clean.

## Self-check

The forks found five issues, SC1 to SC5, and each got its own fix commit. After those fixes the gate passed on loomcli, beamcli and adoptcli (2453 passed, 0 failed), and the comment lint is clean.

- **SC1** — fix-code-consistency, MEDIUM, **fixed** (7451b532e). The landing re-check's beam-owner line named `lym adopt <slug>`.
  - `pawlRecheck` now passes the subject `ownerOfSubject` returns, and `pawlRecheckLines` takes `beamSubject`.
  - Added the `ARootDrivenBeamAnotherMachineOwnsNamesAdoptOfWhatItMovesWith` row to `TestPawlRecheckLines`.
  - Red-checked with `slug` passed again: the new row failed with "run `lym adopt b`" against a wanted "run `lym adopt root`". Then restored.
- **SC2** — fix-proposal, MEDIUM, **fixed-differently** (7451b532e). For a root-driven beam, F5's `StartDobby` now brings nothing up while the driving dobby is live, as the fork proposed. A refused or interrupted landing therefore no longer starts a prime orch the operator left down.
- **SC3** — fix-code-consistency, LOW, **fixed** (16fb66dc0). The `lym beam start` long help, the flag help, `beamcli/doc.go` and the `ownedTargets` doc now say self-driven. `dobbyengine.OwnedWorktrees` (`internal/dobbyengine/start.go:99-118`) skips a root-driven beam.
- **SC4** — fix-code-consistency, LOW, **fixed** (b5d00e162), in `internal/loomcli/decisioncmd.go`.
  - The help now says the orch that drives the beam runs the decision verbs.
  - `internal/loomcli/doc.go:56` and `docs/overview.md:1524` are left as they are. They describe the caller rule's beam chain, which is read from the origin records and holds the beam's orch name whether or not that orch runs, so they still describe the code.
- **SC5** — fix-proposal, LOW, **fixed** (79c48561d). The `archiveSubject` doc in `internal/adoptcli/archives.go` says an open root-driven beam moves with the subject above it.
- fix-code-correctness returned no findings.

## Disputed

None.

## Deferred

- **F7:** the parent must decide whether to accept the gap as a recorded follow-up or order a per-beam describer. The evidence and the size of the redesign are in the F7 `reason` above.

## Rulings

None reached this round.
