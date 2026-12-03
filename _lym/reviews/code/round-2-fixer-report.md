---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: deferred
    reason: "Deferred for the second round in a row. D10 of the decision record asks that Dobby's reservation record the kind and model of the run's first row and that the admission rate the session by them; battencli.AdmitTaskStart calls ReserveAccount with both empty. No reader gives those two values before the run starts. loomrecipe.Expanded of a task's board recipe yields rows holding a name, an engine, an untyped config map and block gates, with no accessor for the first row that launches a session, its session kind or its model key; which row that is depends on the block gates, and kind and model are settled by each row engine's own wiring. Building that reader is a design across the recipe engines, beyond a fix of this finding's site. The parent must either record an entry that amends D10 so Dobby reserves with no kind or model and the admission rates the session by the account's own measurements, or send the run back to the step that writes the plan to design a first-row reader whose result reaches AdmitTaskStart through Deps.AdmitStart."
  - id: F4
    disposition: fixed-differently
    reason: "Made the proposed clear on all three early returns of startReady, through one helper, and also clear on a tick that holds the scheduling. A catch-up standing owed from the top of a tick, an anchor move and an adopt hold skip startReady altogether, so the proposed change alone left the stale wait the finding describes under a standing catch-up."
---

# Round 2 fixer report

## What changed

- **F1** (`3cf86ff9b`): `launchRequest` has a `resume` field, set by `Claude.Prepare`.
  A resume that no run record decides picks with `activeLaunch{}`, on both the told-worktree and the no-worktree path.
  New test `TestClaude_ResumeWithNoRunDirLaunchesWhereItsTranscriptWasCarried` seeds kind-specific samples, carries and checks with an empty run directory, then runs `Prepare` for kind `build`, model `opus`.
  Red-checked: with the zeroing line removed it failed, the run record naming account 2 where the transcript was carried to account 1.
  The fix's unverified facts: the sample log is seeded through `updateCacheRecord` on `samplePath`; the lookup ahead of the launch (`launchConfigDir`) writes nothing that could flip the pick.
  A usage reading or ledger write by another session between the carry and `Prepare` can still flip it, the residual risk the review names.
- **F4** (`bd2d73018`): `clearEveryAccountWait` runs on the three early returns of `startReady` and, in `tick`, when the scheduling is held.
  The subtest for the `beam.max_runs` hold became a table over the holds: runs filling `beam.max_runs`, `beam.max_runs` 0, a ready beam, a catch-up owed during the tick and a catch-up standing owed.
  Red-checked: with the helper's clear removed, the four new rows of `TestStartReady_AccountAdmission` failed with the wait still recorded.
  The `beam.max_runs` filled-by-runs row covers the clear that already existed and was not part of the break.
  The fix's unverified fact: the harness takes `maxRuns` 0, as another subtest of `starts_test.go` already does.
- **Self-check** (`5b8e7ca71`, and `_lym/landing/summary.md`): comment wording of the resume pick, and the change description's resume design decision.
  `lym loom validate-description` passes.
- **Gate repair** (`02c64e937`): the gate found two wrapped comment lines, the resume sentence in `claudeengine/doc.go` and the doc comment of the new resume test.
  Both are rewritten with each sentence on its own line; no code changed.

The last gate run over `internal/shuttleengine/claudeengine` and `internal/dobbyengine` passed tier0 with no failure and 10 tests skipped.

## Self-check

- fix-code-correctness, LOW, the resume docs claim one account for an engine told no hub board directory: fixed as proposed, merged with the next line.
- fix-consistency, MEDIUM, the resume docs state an unconditional one-account guarantee: fixed; both now claim only that kind and model do not part the picks.
- fix-consistency, LOW, the `launchRequest.session` comment is stale for a resume: fixed as proposed.
- fix-proposal, LOW, the same `launchRequest.session` comment: fixed, merged with the line above.
- fix-consistency, LOW, the change description's resume decision omits the pick for no known kind: fixed as proposed.
- fix-affected-set: no findings.
  Its note that an engine told no hub board directory reads the transcript from the first known directory while `Prepare` picks is covered by the doc wording above; that behaviour predates this round and is unchanged.

## Disputed

## Deferred

- **F2**: see its `reason` above.

## Rulings
