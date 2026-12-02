```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the Weaver waiting-status fix in `record.go`, `run.go` and `run_test.go`.

No findings.

- **Set path:** with a needs-parent verdict, `endAttempt` sets `in.Record.Status = waiting` before `saveRunState`, so the status is saved. `in.Record` is `st.Batches[number]`, the same record `runBatch` holds. The fixer's red-check also reloaded the state from disk and saw the status, so it round-trips.
- **Clear path:** in `runBatch`, the next attempt resets `waiting` to empty before it is appended and saved. Taking the batch done afterwards overwrites the status through `MarkTerminal(digest.Status, …)` at `record.go:208`.
- **Readers:** none treats `waiting` as an error or as done.
  - The done-only checks are `runplan/begun.go:31` and `:100`, `runplan/pending.go:106` and `weaverengine/run.go:607`. They all require `Terminal` and `Status == done`, and the batch is not terminal while waiting.
  - The one reader of `waiting` is `battencli/overview.go:180`, which draws `asks the parent`. That is the intended effect.
  - The websterengine helper that reads `waiting` is not in Weaver's call path.
- **Test:** the new assertion at `run_test.go:569` fails with the `record.go` line removed. That is the fixer's own run, which showed `batch status = ""; want "waiting"`; I did not re-run it. It passes with the line restored, so it covers the defect.
- **Gap, not a defect:** a resume that stops before reaching `runBatch` leaves `waiting` set. It still draws `asks the parent`, which is correct for a batch with no new attempt.

Tool calls:
1. Grep for `Status` comparisons across `runplan`, `weaverengine` and `battencli`, to find every reader of the batch record's status, which my context lacked.
2. `grep` for `MarkTerminal` in `progress.go`, to confirm it overwrites the status. It returned nothing, so I relied on the review's claim and the `record.go:208` call site shown in context.

No throwaway repositories created.
