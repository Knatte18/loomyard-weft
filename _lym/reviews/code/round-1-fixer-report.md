---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The site was not found by the reviewer; the fix sets an empty in-memory local layer (configengine.Dirs.Local = &LocalDocuments{}) on the dirs roleRequests reads, which drops every module's local file and keeps the tracked layers."
  - id: F5
    disposition: fixed
---

# Fixer-report, round 1

## Changes

- **F1** (commit `orchcli: fix F1, F3, F4`): `StatusAbandoned` is declared once in `internal/boardengine/draft.go`.
  `siblings.go` and `mayStillSendMail` compare against it, and the `statusAbandoned` const in `orchcli` is gone.
  The `AbandonedTask` row of `rolerequests_test.go` takes `status(boardengine.StatusAbandoned)`.
  Red-check: with the abandoned comparison removed from `mayStillSendMail`, `TestReleasedRunSettings_TurnARequestOnOnlyForAReleasedTaskOfTheOrchsBeam/AbandonedTask` ran and failed with
  `releasedRunTurnsOn(loom.code.review_ask_parent) = true; want false`. The code is restored and `git diff` shows only the intended change.
- **F3** (same commit): `releasedRunSettings` takes a `parentOf` function.
  `releasedRunSettingsAt` passes `hubgeom.ParentOf(prime, slug)`; the test passes `boardengine.ParentBeam`.
  A task with a status takes its parent from `parentOf`, since its run has a pair and an origin record may exist;
  a task with no status has no pair, so the board's `ParentBeam` decides without reading git, which settles the review's unverified point on cost.
  An error from `parentOf` is returned naming the task, which turns every request on.
- **F4** (same commit), fixed differently: the review left the site open. `roleRequests` sets `dirs.Local` to an empty `configengine.LocalDocuments`,
  so `readLayer` finds no local layer for any module while the tracked layers still load.
  This also drops the local layer from the `board.default_recipe` read, which matches what a task pair reads.
- **F2** (commit `orchrole: fix F2, F5`): the pair-worktree prohibition and the no-test-suite and gate-copy lines moved from `role-run-calls.md` into `orch-role.md`'s Working rules, word for word, and were deleted from `role-run-calls.md`.
- **F5** (same commit): `role-run-calls.md` now says "the role's run loop", and `role-cold-agents.md` says "your Releasing notes pass in `role-autonomy.md`".
- Self-check follow-up (commit `orchrole: fix self-check`): `role-triage.md` names `role-autonomy.md` after "your Releasing notes pass".

Gate: `lym gate test` of `./internal/orchcli ./internal/orchengine ./internal/boardengine ./contracts/orchrole` passed at tier0 (1794 passed, 0 failed).
`lym loom lint-comments` reported ok.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: LOW, `contracts/orchrole/role-triage.md:37` carried the F5 phrase without its file: fixed as proposed.
- Every fork returned a report; none is missing. Lens reports are saved beside this file.

## Disputed

None.

## Deferred

None.

## Rulings

None.
