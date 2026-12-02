```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function and branch the diff adds or changes on concrete inputs.

**Function / branch, the case I ran, verdict**

- `runplan.BatchState.MarkTerminal`, status `done` at a CET time: sets `Terminal`, sets `Status`, and stamps `EndedAt` as an RFC 3339 UTC string. Correct.
- `runplan.CarriedBegunAt`:
  - nil prior: gives now in UTC. Correct.
  - Prior with `BegunAt`: keeps it. Correct.
  - Prior with only `SpawnedAt`, a record written before the field existed: keeps the spawn. Correct.
  - Empty prior: gives now. Correct.
- `runplan.Progress`:
  - nil state gives nil. Correct.
  - Partition with an empty `Cards` entry: skipped, no index panic. Correct.
  - Record absent from the partition: appended by number. Correct.
  - Nil map value (`Batches[n] = nil`): skipped in the unpartitioned pass, and treated as not begun in the partition pass. Correct.
- `batchProgress`:
  - Record with no cards and no partition cards: names `NN-&lt;slug&gt;`. Correct.
  - Record with empty `BegunAt`: falls back to `SpawnedAt`. Correct.
  - Malformed stamp gives the zero time. Correct.
  - Non-terminal record with a leftover `EndedAt` (Webster `recordWaiting` flips `Terminal` false on an existing record): `EndedAt` is ignored. Correct.
- `overviewBatchLines`:
  - Four batches, one done: count line `1 of 4 done, 3 left`. Correct.
  - Failed batch: counted as left. Correct.
  - Empty slice: never reached, because the caller guards `len &gt; 0`. Correct.
- `overviewBatchState`:
  - Not begun: `waits`.
  - Terminal with both stamps: `&lt;status&gt; &lt;took&gt;`.
  - Terminal from before the fields existed (no `EndedAt`): status word alone.
  - Webster waiting: `asks the parent`.
  - Begun while the child is blocked: `stopped`.
  - Begun while the child runs: `running &lt;elapsed&gt;`.
  - All correct for Webster. For Weaver, see finding 1.
- `withBatchDuration`, end before start: `FormatMinutes` clamps it to `0m`. Correct.
- `resolveChildImplementer`, pair resolve fails: returns `"", nil`. Correct.
- `resolveChildImplementer`, seam refusal: falls back to the setting's state, which can be nil, and nil gives no lines. Correct.
- `pairImplementer`: the run state passes through, and `fixerTimeout` ignores it. Correct.
- `DobbyLines`, run with `Batches`: each batch line is indented twice under the run line. Correct.
- `DobbyLines`, unreadable cells: `Batches` stays empty, because `overviewRunCells` is not reached for it. Correct.
- Weaver `beginBatch`, nil record: `BegunAt` equals `SpawnedAt` from `deps.clock()`. Correct.
- Weaver `beginBatch`, retry of a non-terminal record: the record is not replaced, so `BegunAt` is kept. Correct.
- Weaver `beginBatch`, terminal record: Weaver only marks a record terminal as done (`checkRecordable` runs only for a recordable verdict, whose OK report maps to done), so a fresh batch never reuses a done number. Correct.
- Weaver `checkRecordable` and `recordDoneWithoutSpawn`: stamp `EndedAt` through the injected clock. Correct. On a re-entry, `EndedAt` is the re-entry time, not the attempt's end; the display only shows a longer duration.
- Webster `BeginBatch`, re-begin with a prior record: carries `BegunAt`. Correct.
- Webster `recoverSpawn`, prior failed or dead: carries `BegunAt`, and `SpawnedAt` is reset for the timeout. Correct.
- Webster `RecordBatch`, `RecheckFailedBatch` and `PersistRecoveryTerminal`: stamp `EndedAt` with `time.Now()`. Correct.
- Webster `failBatch`, a call to `in.Now()` that is now unconditional: every production caller sets `Now: time.Now` (`recordbatch.go:214,637,699,892`, `recoverbatch.go:818,873`), so there is no nil-func panic. Correct.
- Terminal writes that bypass `MarkTerminal`: none. The only other `Terminal =` write is `waiting.go:26`, which sets false.

**Findings**

1. LOW · design · `internal/battencli/overview.go:182` (`overviewBatchState`): a Weaver batch that asks the parent never shows `asks the parent`.
   - That branch keys on `Status == DigestStatusWaiting`, and only Webster's `recordWaiting` writes that status (`internal/websterengine/waiting.go:27`).
   - Weaver records a needs-parent attempt as an attempt outcome (`internal/weaverengine/record.go:96-97`) and never sets the batch record's `Status`.
   - So a Weaver batch waiting on the parent shows `running &lt;elapsed&gt;` or `stopped`, which contradicts "both implementers show it the same way" and the summary's claim for that state.

No other correctness findings.

Tool calls:
1. The `failBatch` callers' `Now` fields and `archiveStaleReport`'s use of `now`. My context had only the `recordbatch.go:637` and `recoverbatch.go:873` callers, not the rest, and the diff made `in.Now()` unconditional.

No throwaway repositories were created.
