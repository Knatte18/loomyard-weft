```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals fixed as proposed (F1, F2, F4, F5). I found one LOW issue, on F1.

**LOW: F1, `readBatchWaits` / `waitEnd` in `internal/reportengine/timingwaits.go`.** In a run in flight, a resumed Weaver attempt that is still running counts as `batch_waiting` up to the snapshot.
- On re-entry, `internal/weaverengine/run.go:449-453` clears `waiting` and appends the attempt with `saveRunState` only. The next Weaver commit of the file is `endAttempt`'s (`record.go:135`).
- Until then the newest committed copy is the waiting one, so `pending` stays open and runs to the span's close. `halt` no longer covers that stretch once the row is running again.
- The proposed close, read from the next commit's copy, only corrects the figure after the attempt ends, unless some other writer commits the file mid-attempt. I did not establish whether one does.
- The changed texts (the `readBatchWaits` doc comment, the `reportengine/doc.go` batch_waiting paragraph and `summary.md`) say only "with no next commit the wait stays open". None says that this includes an attempt already running. Reading committed history alone cannot close it, so the sound change is one sentence stating the limit.

**F2:** no finding. `**Blast radius:** dobby` is one word, as `contracts/specs/loom-final-summary-spec.md:42` requires.

**F4:** no finding. `websterengine.StateRel()` joins the same directory and file name as the deleted helper.

**F5:** no finding. I did not establish what the Harden ring's review target is, beyond the phase table mapping its rows to `PhaseReview`.

**Webster's close at the next commit (kept by F1):** no case found against it. `internal/websterengine/waiting.go` resumes only through `begin-batch` or `recover-batch`, and the review cites both as committing at spawn. I did not re-read those two sites.

No throwaway repositories created.

Tool calls:
1. grep for `waiting` set and clear sites in webster: my context lacked webster's code.
2. grep for blast radius rules and hardener rows: the validator and the phase table were not in context.
3. read `waiting.go` and `description.go`, and grep the contracts: the resume verbs and the meaning of the blast radius line were not in context.
4. grep the blast radius spec and read `hardenerPhases`: the table body was not in context.
5. grep for the hardener's row definitions: what the Harden ring reviews was not in context.
