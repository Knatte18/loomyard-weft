```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer proposals the fixer carried out (F2, F3, F4).

**MEDIUM (F2): `internal/websterengine/render.go` `RenderProgress`, guard `bs.Status == DigestStatusDone`; also the stencil's "Under a `done` batch's line", the doc comment, and the summary bullet**

The proposed guard hides lists that were computed, not only the lists that never were.

- **`stuck` from `record-batch`:** `recordbatch.go` sets `digest.Deviations` and `digest.Departures` from the post-batch pass and `BatchDepartures`, with `Renames` coming from `Distill(report)`. It persists all three whether the status is `done` or `stuck`.
- **`stuck` or `dead` from recovery:** `PersistRecoveryTerminal` returns early only for `waiting` and for suspect or other failures. Otherwise it sets `digest.Deviations` and `digest.Departures` for any status.
- **Concrete case:** batch 2's recovery ends `dead` with `recovery_retry: false`, having committed work with a `Pattern-Departure:` trailer, and the session ends before writing its summary. The resumed Master reads `02-x: dead`, runs no recovery, writes `outcome: stuck`, and cannot name the departure.
- **Regression:** the merge base and the pre-fix HEAD both showed that departure; `git diff 5d45ab181 HEAD` shows the old suffix was guarded only by `bs.Digest != nil`. The reviewer's "restricting the lines to `done` loses nothing" rests only on the stencil's summary sentence about `done` batches. That sentence also asks the summary to name "each batch's deviations, departures and renames".

F2's premise concerns only `failBatch` digests. The narrower guard `bs.Status != DigestStatusFailed` resolves it and keeps the computed lists. The stencil, doc comment and summary bullet would need to follow: every terminal batch except `failed`. The test row's `failed` case still holds. I did not check whether any other path persists a `dead` digest without computing the lists.

**F3:** no findings. `strings.Fields` only changes whitespace runs inside a rename's fields.

**F4:** no findings.

Tool calls (2 of 6):
1. Read `recordbatch.go:555-645` and `recoverbatch.go:755-835`: how non-`done` digests get their lists was not in context.
2. Read `recoverbatch.go:702-756`: the early returns in `PersistRecoveryTerminal` were not in context.

No files changed, no commits.
