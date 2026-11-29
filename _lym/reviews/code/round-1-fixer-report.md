---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Applied the proposed guard, docs and rows, but did not keep the refusal text verbatim: it said `the run session`, which is false for a prime agent such as ly:board-tidy, so it now says `the agent session`."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "Reading an undated entry as now in queueStamps alone breaks a move placed after one: the entry stays unstamped in storage, sorts last under the new compareQueued, and so lands behind the moved task. queueStamps also stamps each undated task ahead of the moved one."
  - id: F6
    disposition: fixed-differently
    reason: "Not every non-task takes `lym board promote`: Store.promoteTo refuses a project (store.go, `a project is never made a task`), so a project's way forward names its member tasks. A note's way forward says to release only if the promote leaves a draft, since a Sketch's promote releases it (board.go, the raddle branch)."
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
    reason: "The proposed doc line bounds the stamp at one second past now, which the code does not hold: later(times[at-1]+1s, now) has no upper bound. The line says the stamp may lie past now and gives no figure."
---

# Round 1 fixer report

## Changes

- F1: `MoveInQueue` admits only an empty strand name or an orch (`isOperatorOrOrchSession`, `taskguard.go`); the doc comment, `doc.go`, the command's Long and the change summary say so. Rows `APrimeAgentSessionIsRefused` and `AnOrchSessionMoves`.
- F2: `TestFabricReplay` rows for a `released` only the commit changed, and one both sides changed.
- F3: `TestReleaseStamp` promotes a Sketch and checks its stamp.
- F4: `Store.MergeTasks` keeps the release stamp of an entry it upserts again; `TestReleaseStamp` merges the task into itself.
- F5: a task with no queue time sorts last, and a move stamps the undated tasks it has to; `TestQueueOrderAndPositions` row and a `TestMoveInQueue` subtest.
- F6: `checkMovable` picks the way forward by the entry; row `ANoteIsRefused`.
- F7: the board skill documents `lym board queue`, `queue` and `q<n>`, and the orch role names the verb.
- F8: `TestMoveInQueue` rows for the later-than-now last place and the absent anchor, a beam-queue subtest, and a rename step in `TestReleaseStamp`.
- F9: `stepQueue` rows for `to` last and a numeric id anchor.
- F10: the change summary's Merge danger says what a mixed-binary hub does.
- F11: `queueStamps` doc line.

Commits: F1, F3, F4, F5, F6, F8 and F11 in one, F2, F7 and F9 each in their own, then one for the self-check, and one that breaks two comment lines the gate found over 120 characters (`boardengine/doc.go` and `store.go`, no code change), and one that rewrites the `doc.go` line as two sentences after the gate rejected its break inside a sentence. F10 changes only the change summary under `_lym`, which is not committed here. Nothing was pushed by this session.

## Self-check

- fix-consistency, MEDIUM, `MoveInQueue` doc omits the undated stamping: fixed.
- fix-consistency, LOW, summary "Moving a task" omits it too: fixed.
- fix-consistency, LOW, summary "Tests" not updated: fixed.
- fix-code-correctness, LOW, a Sketch's way forward named a release the promote already does: fixed.
- fix-proposal, MEDIUM, `queueStamps` doc states a one-second bound: fixed (F11 now fixed differently).
- fix-proposal, LOW, an unstamped released task still loses its place in a merge into its own slug: fixed. The merge stamps it with its pre-merge created date. No test was added for this branch, as the finding is not a coverage gap. A released task with neither stamp nor created date is still re-placed by the merged created date.
- fix-affected-set: no findings.

## Verification

- `lym gate test` on `internal/boardengine`, `internal/boardcli`, `internal/orchengine`, `internal/battencli` and `cmd/lym`: tier0, no failures.
- `lym gate test --tier 1` on `internal/boardcli` and `cmd/lym`: no failures. `TestCLI/Queue` ran and passed.
- After the comment-line repair: `lym gate test ./internal/boardengine`, tier0, no failures.

## Disputed

None.

## Deferred

None.

## Rulings

None.
