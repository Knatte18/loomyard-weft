---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Built as proposed, with three changes. A settle that made no task still batches, since it has no release to ask. A hand-on with no listed note left opens with 'no listed note is left to bundle', because the proposed append would follow the line's own 'releasing none' ask. The hand-on also repeats the stored waits of notes still listed and of removed notes, since the waits of the made tasks alone lose them."
---

# Round 2 fixer report

## What changed

F1, in commits `d6fa60b5f`, `4fe14028e` and `c9a7a0a63`:

- `internal/dobbyengine/triageagent.go`: `TriageAgentState` stores `Releases` and `Waits` at the agent's start.
  Where `Releases` holds and a task was made, the `[dobby triage-agent]` line goes at once, never batched, and asks for each task's release after its waits.
  A hand-on asks the same.
- `internal/dobbyengine/triage.go`: `oldestFirst`, `noteWaits` and `releaseClause`.
- The triage-agent stencil, `role-triage.md`, `orch-role.md`, the `autonomy-kind-triage` and `autonomy-kind-notice` stencils,
  the engine's `doc.go` and `docs/overview.md` state the release.
  Both triage rule texts also release only a task that is still a draft.
- `_lym/landing/summary.md`: the design decision and the Tests section, including the corrected name of `AReleaseDraftReadingAtOperatorKeepsTheDraftOffer`.
  `lym loom validate-description` passes.

The `fix` key named the `TestTriageAgent` settle subtest as unverified.
It is the table of concluded rows, read in `internal/dobbyengine/triageagent_test.go`.

Red-checked in tier 0 with `-run TestTriageAgent`:

- With the release ask removed from the settle and hand-on paths, these rows failed:
  `ASettledReportWhoseTasksTheOrchReleasesIsNeverBatched` (no post, and a batched settle event),
  `AnEscalateHandsTheLineOnWithItsQuestion`, `AReportThatDoesNotReadHandsTheLineOnAtTheDeadline`
  and `NoReportByTheDeadlineHandsTheLineOn` (no release ask on the hand-on).
- With the no-note-left opening and the listed notes' stored waits removed,
  `AnEscalateHandsTheLineOnWithItsQuestion` and `AHandOnKeepsAListedNotesWaitOnTheAgentsTask` failed on the posted line.

The last gate run over the committed code, `lym gate test --guards` on the engine, stencil and orch-role packages, passed.

## Self-check

- fix-code-correctness, MEDIUM, a hand-on drops a listed note's wait on a task the agent made: fixed as proposed.
- fix-code-consistency, LOW, `autonomy-kind-notice.md` names no release for a `[dobby triage-agent]` line: fixed as proposed.
- fix-proposal, MEDIUM, the release ask can name a task already released, running or done: fixed as proposed, in both rule texts.

## Disputed

None.

## Deferred

None.

## Rulings

None.
