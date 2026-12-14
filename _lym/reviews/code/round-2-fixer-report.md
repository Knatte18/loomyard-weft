---
dispositions:
  - id: F1
    disposition: fixed
---

## What changed

- **F1** (commit `b3248c4ff`): only a driver run's notes wait for the run that filed them.
  - `internal/beamcli/dobbytriage.go`: `filingRunsInFlight` leaves a filer of any other profile out of the map.
    The new `driverRunMatcher` reads the profile from the filer's board entry,
    else the default of its recipe (`board.default_recipe` for a task naming none) from the hub's run profiles.
  - `internal/beamcli/dobbyintake_integration_test.go`, `TestHubIntakeDeps_ReadsTheBoard`:
    the filers that should wait take profile `driver`, `remote-task` by darn's default,
    and the new in-flight `plain-task` note carries neither `FiledByRun` nor `FilerInFlight`.
  - Wording now says only a driver run's notes wait: `docs/overview.md`, `README.md`, `contracts/orchrole/role-triage.md`,
    `internal/dobbyengine` (`doc.go`, `triage.go`, `template.yaml`, the filer-wait flag text in `reinterpret.go`)
    and `internal/beamsetting/beamsetting.go`.
  - `_lym/landing/summary.md` says the same, and `lym loom validate-description` passes on it.
- **Self-check fixes** (commits `4559a2177`, `16bbc7a04`):
  a profile that does not read logs under an episode of its own,
  and the `beam.triage_batch_min` cap flag text says only a driver run is waited for.

### Red check

`TestHubIntakeDeps_ReadsTheBoard`, tier 1:

- With the non-driver filter disabled it failed on `plain-followup`, which read `FiledByRun` and `FilerInFlight` true.
- With the recipe-default fallback disabled it failed on `remote-followup`, which read both false.

Both breaks were restored, and `git diff` was empty afterwards.

## Self-check

- fix-code-correctness, LOW (a profile failure shared its log episode with the run-read failure): fixed, commit `4559a2177`.
- fix-code-consistency, LOW (the batch-cap flag text still said every filing run is waited for): fixed, commit `16bbc7a04`.
- fix-proposal, MEDIUM (the narrowing also drops the `batch` wait ordinary runs had before this branch): deferred, below.

## Disputed

None.

## Deferred

- **fix-proposal, MEDIUM.**
  For the parent: under `batch`, the default cadence, an ordinary run's note no longer waits for its run,
  so one run's follow-up notes can reach the orch on several lines while the run is still going.
  Before this branch they waited for the run and went together.
  Ruling `arbiter-r1-06091a` argues from `immediate`, and its sentence "Only a filer task whose run profile is driver
  (runprofile.DriverProfile) sets FiledByRun and FilerInFlight and waits for that run" names no cadence, so it is carried out as written.
  What closes this: the parent records either that the `batch` wait is dropped on purpose, which needs no further change,
  or that ordinary runs keep the wait under `batch`, which needs a fix round in `internal/beamcli/dobbytriage.go`,
  the triage engine and the docs.

## Rulings

None reached this session by message.
F1 carries out ruling `arbiter-r1-06091a`, as the review's `fix` key states it.
