# Card 3 — webster-records-parent-waits

**Edit:**
- `internal/websterengine#recordWaiting`
- `internal/websterengine#BeginBatch`
- `internal/websterengine#recoverSpawn`
- `internal/websterengine_test#TestRecordBatch_NeedsParentWaits`
- `internal/websterengine_test#TestBeginBatch_Record`
- `internal/websterengine_test#TestRecoverBatch_WaitingResume`

**Extends:**
- `internal/websterengine/doc.go`

**Uses:**
- `plan:internal/runplan#BatchState.OpenParentWait`
- `plan:internal/runplan#CarriedParentWaits`

**Intent:**
Webster records each wait of a batch on its parent in the batch record, so the timing report can count it.

- `recordWaiting` calls `bs.OpenParentWait(now())` beside setting the status `waiting`.
  Both of its callers, record-batch and recover-batch, pass `time.Now`, so both paths that record a batch waiting open the wait.
- `BeginBatch` builds the fresh fork record with `ParentWaits: runplan.CarriedParentWaits(prior, spawnedAt)`, so a re-begin that resumes a waiting batch closes its wait at the resume.
- `recoverSpawn` builds the fresh recovery record the same way, with its own `spawnedAt`, so a `recover-batch --answer` resume closes the wait.
- A batch that then turns terminal closes any wait still open through `MarkTerminal`, card 2.
- `doc.go`'s `# A batch waiting on its parent` section gains one sentence: each wait is kept in the batch record's parent waits, opened when the batch is recorded waiting and closed when begin-batch or recover-batch resumes it.

Tests, tier0, all extending existing ones:
- `TestRecordBatch_NeedsParentWaits` asserts the waiting batch holds exactly one parent wait, open, its `From` an RFC 3339 time.
- `TestBeginBatch_Record`'s row "a re-begin of a batch waiting on its parent ..." gives its prior record one open wait from a literal time.
  Its check asserts the fresh record holds that wait with `From` kept and `To` set.
- `TestRecoverBatch_WaitingResume` gives its prior record one open wait from a literal time.
  After the answered resume, it asserts the record holds that wait closed at the fake clock's time.

Together they add under 0.1 s to one `tier0` run.

**ImpactSummary:** Webster's waiting, re-begin and recovery records now carry the batch's parent waits; no verb's output or refusal changes.

**Commit:** 3: webster records when a batch waits on its parent
