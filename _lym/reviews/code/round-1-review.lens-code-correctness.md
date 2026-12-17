```yaml
lens: code-correctness
outcome: reported
```

Task: review the correctness of the code the diff changes (lens `code-correctness`).

**List: function or branch, case run, result**

| Code | Case run | Result |
| --- | --- | --- |
| `reviveSession`, not stalled | busy, idle-done | skipped, not in `stopped`: correct |
| same | record read fails in `skippedStop` | skip note kept and the revive ends with the error, as it already did for a stalled session's `Update`: correct |
| `skippedStop` | covered slug | not listed: correct |
| same | orch strand | not listed: correct |
| `stateWayOut` | asking (ask) | answer in the pane: correct |
| same | idle-stalled (no-output or interrupt) | creel post reaches an idle session through its waiter or the bell: correct |
| same | asking (awaiting-input), PR-review session | **wrong**, finding 2 |
| same | idle-fresh | **left out**, finding 5 |
| same | dead | reed reads a strand whose engine exited as not live, so `Sessions()` drops it: correct |
| same | unknown or zero state | empty way out, skipped only: correct |
| `reviveSession`, sent | turn start seen or not | not listed, and the line landed: correct |
| same | condition unmet | skipped only: correct |
| `sendStop` | draft (`Draft: true`) | clear the box, then revive: correct |
| same | not landed | way out correct, **reason carries pane text**, finding 4 |
| same | rewind picker open, no input box, operator typing | the generic text fits: correct |
| same | gate hold, pane too short, failed capture or run lookup | **wrong way out**, finding 3 |
| `Revive` init | no sessions | `stopped` is `[]`, not null: correct |
| `reviveAndTell` | error part way | stops found so far are mailed and the error is returned: correct |
| `tellParents` | nil slice | no-op: correct |
| same | post fails | `not_told` set, logged, no revive failure: correct |
| same | `false, nil` | happens only when no orch strand is recorded, so the fixed text is accurate: correct |
| `tellParent` | worktree does not resolve | error goes to `not_told`: correct |
| same | member of a beam whose orch is held but reads down | **wrong receiver**, finding 1 |
| `ReviveStalled` | refusal only | parent mailed, then `reviveError` as before: correct |

**Findings**

1. **MEDIUM, design, `internal/tendercli/stopped.go:57`.** The mail can bypass the run's own parent orch.
   - `tellParent` passes the run's pair to `NotifyRunFromHalt`, which is meant for a run whose pair is absent. The walk therefore starts at the pair.
   - `Destination` accepts a held but not live orch only when the worktree is the start itself. For a member of a beam, the beam is not the start.
   - Case: the beam's orch strand is held by reed but reads down. The notice goes to the next live orch above or the prime's, and `parent_told` is true. Every other halt notice for that run stays with the beam's orch.
   - Fix: start the walk at the pair's recorded parent, as `NotifyParentHalt` does, and keep the topic tag. A beam's own sessions may keep the beam as start, as `Asker` does.
   - Evidence: `internal/orchroute/walk.go` (`Destination`, `FromPair`, `Asker`); the doc comments of `NotifyRunFromHalt` and `NotifyParent` in `internal/orchcli/notify.go`; `notifyRunParent` in `internal/battencli/notices.go`, which uses `NotifyParentHalt` when the pair is present.

2. **MEDIUM, design, `internal/tenderengine/stopped.go:52`.** A PR-review session resting between operator turns is reported as stopped.
   - It is `Interactive` and `Unawaited` and declares no output files, so each finished turn reads asking (awaiting-input).
   - Every revive covering that pair mails the orch to "answer the question it waits on, or tell it to carry on, with `lym creel post`". Nothing is stuck, and the session is the operator's to answer.
   - Fix: leave out awaiting-input for such sessions, or word its way out as the operator's answer in the pane.
   - Evidence: `internal/landingshed/prsession.go:160-173`; `judgeTurnEnd` in `internal/shuttleengine/sessionstate.go`; `OutputsExist` in `internal/shuttleengine/sessionread.go`.

3. **MEDIUM, design, `internal/tenderengine/stopped.go:60-66`.** Every send error other than a draft or an unlanded line gets "close any menu open in its pane, leave its input box empty and stop typing there". Three cases that reach it need another step:
   - Gate hold ("the run's gate is evaluating the writer's output, a gate fixer included"): wait for the gate to finish.
   - A pane that is too short: enlarge it.
   - A failed pane capture or run lookup: fix the named cause.

   In these cases the following `lym tender revive` is refused again.
   - Fix: choose the step by cause, with a neutral "clear the cause named in the reason" as the default.
   - Evidence: `gateHoldRefusal` in `internal/shuttleengine/gatehold.go`; `SendConditioned` and `conditionedReading` in `internal/shuttleengine/conditionedsend.go`; `judgeReadiness` in `internal/shuttleengine/readiness.go:157`.

4. **LOW, design, `internal/tendercli/stopped.go:55` and `internal/tenderengine/resume.go:589`.** For an unlanded line, the mail embeds the session's pane text.
   - `sendErr.Error()` ends with "The pane's last lines:" and up to 15 lines of pane content. That becomes `Reason`, so the one-line notice turns into a multi-line mail with the way out buried after raw pane text.
   - Fix: use a short reason for the mail and keep the full error in `not_landed`.
   - Evidence: `failUnlanded` and `withPaneTail` in `internal/shuttleengine/send.go:847-864`; `paneTailLines` in the same file.

5. **LOW, design, `internal/tenderengine/stopped.go:48-57`.** An idle-fresh session is never listed. It has started or been cleared and has had no turn since, for example because its prompt never landed. It is not busy, not finished and not covered, yet it gets only a bare skip note. The package doc's list of what is "no such stop" does not name it either.
   - Fix: list it with the `lym creel post` way out, or name the exclusion in `doc.go`.
   - Evidence: `SessionIdleFresh` in `internal/shuttleengine/sessionstate.go`; the Revive section of `internal/tenderengine/doc.go`.

**Tool calls (3)**
- `notify.go:45-61`, `NearestLiveOrch`, `failUnlanded`/`withPaneTail`, and a search for interactive specs: one hop beyond the notifier, send and state code I had.
- A search for dead-state readers and reed's liveness: the context did not show whether a dead session can sit in a live pane.
- `serverpanes.go:85-150`, a search of reed's `Live` assignments, and `prsession.go:150-180`: needed to settle that question and the PR session's spec.

I created no throwaway repository.
