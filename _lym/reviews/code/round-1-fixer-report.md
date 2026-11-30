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
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "The review proposes clearing the dependency's ahead_of in a t.Cleanup; the test clears it inline instead, because a mark left standing would make the later Plan-Write assertion in the same subtest pass whatever the status says (aheadwiring.go countsAsPlanned returns false on any ahead_of)."
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
---

# Fixer report, round 1

## Changes

- F1: `startOver` clears the mark before it removes the record; a new row covers a failed clear and the retry.
- F2: `PastPlanApproval` walks `on_done` and `on_stuck`; rows added to `TestPastPlanApproval`.
- F3: `TestNewAheadVerdictGate` added.
- F4: `TestAheadOfFollowsItsSlugs` covers rename, remove, prune and Sketch.
  Its board lists the `sketch` type, which the Sketch write requires.
- F5: `countsAsPlanned` takes the recipe from `board.RecipeOf`.
  The forged hub's default recipe is `darn` (`internal/boardengine/template.yaml`), so the test's recipe-less entry needs no explicit recipe.
- F6: a snapshot plan that does not parse gets the reason `snapshot plan does not parse: <error>` once the wait has passed.
- F7: the task-branch read error wraps `ErrRecordsTipUnreadable`, and the sentinel's doc names that case.
- F8: the snapshot subtest pushes a commit with `gitkit.CommitOnBare` and reads it back by SHA.
- F9 (fixed differently): the `ahead_of` branch is asserted, with the mark cleared inline.
- F10: the mark subtest asserts the board's HEAD subject, and that an unchanged mark leaves HEAD in place.
  The forged hub's board runs with git.
- F11: role `ahead-check` added with skill list `[scribe:prose]`, and set on the seat.
  `internal/shedrecipe` now imports `internal/agentconfig`, which its import allowlist test admits with a `Loosened-Check` trailer on the commit.
- F12: blast radius is `hub`; `lym loom validate-description` passes.
  The change description also states the F2, F5, F6 and F11 behaviour.
- F13: `EndRaddleEntry` and `ClearProjectRunStatus` call `clearEndedRunFacts`.

A later commit reflows three comment lines that wrapped mid-sentence or reached 120 characters:
the `ErrRecordsTipUnreadable` doc (F7), the `NewAheadCheck` doc (F6) and the `TestNewAheadVerdictGate` doc (F3).
It changes comments only.

Tier0 and tier1 passed over `loomshed`, `loomrecipe`, `boardengine`, `loomcli`, `fabricengine`, `agentconfig`, `shedrecipe` and `shuttleparity` before that reflow.
After it, tier0 passed over `fabricengine` and `loomshed`.
F7 and F13 have no test of their own.
The new tests were not run against the unfixed code.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency 1, LOW, `ClearProjectRunStatus` skips the clear: fixed as proposed.
- fix-consistency 2, LOW, stale `ErrRecordsTipUnreadable` doc: fixed as proposed.
- fix-consistency 3, LOW, allowlist comment says "told Role": fixed as proposed.
- fix-consistency 4, LOW, change description omits the `ahead-check` role: fixed as proposed.
- fix-proposal 1, LOW, F7's wrap against the sentinel's doc and way forward: fixed as proposed for the doc, its minimum change.
  The Stuck reason carries the underlying error, and the way forward is unchanged.
- fix-proposal 2, LOW, a missing board entry would fail every later `Call`: disputed, premise false.
- fix-affected-set 1, LOW, duplicate of fix-consistency 1: fixed.
- fix-affected-set 2, LOW, duplicate of fix-consistency 2: fixed.
- fix-affected-set 3, LOW, duplicate of fix-consistency 4: fixed.

Every fork returned a report.

## Disputed

No review finding is disputed.

From the self-check:

- fix-proposal 2, ground `premise false`: a verdict record exists only on a run that holds its entry, and the board refuses to remove a run-held entry (`internal/boardengine/runlock.go:171-176`, `!kept` returns `RunLockedError`).

## Deferred

Nothing deferred.

## Rulings

No parent ruling reached this round.
