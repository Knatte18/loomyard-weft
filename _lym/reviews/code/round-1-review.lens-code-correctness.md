```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function, branch and error path the diff adds or changes, using concrete inputs.

**What I ran, per function or branch**
- `RecheckFailedBatch`, `recheckable(nil)` and a batch that is not failed: returns nil, nil, nil. Correct.
- `RecheckFailedBatch`, archived report missing or not OK: returns nil and the spawn follows. Correct.
- `RecheckFailedBatch`, HEAD equal to `Digest.HeadSHA` and the drop matching: records done, spends no recovery and clears `DoneCheckReport`. Correct.
- `RecheckFailedBatch`, the done-check still failing: `failCardNotDone` → `failBatch` finds nothing at the report path, so `ArchivedReport` is empty and `archivedEarlier` is restored. Correct.
- `RecheckFailedBatch`, a `PostBatchChecks` error after `RestampFingerprint` or `BindHandles` (a bind I/O error, a non-quarry delta error, a `BatchDepartures` error): the in-memory restamp is never saved. **Finding 1.**
- `RecheckFailedBatch`, record-batch tolerated a parent merge-in, so the report head is behind HEAD: `head != bs.Digest.HeadSHA` and the re-check never applies. **Finding 3.**
- `RecheckFailedBatch`, uncommitted files with HEAD unmoved: no dirty check, and the done-check reads the worktree. **Finding 2.**
- `RecheckFailedBatch`, quarry or index unavailable, mid-merge, or decision record unreadable: returns a plain error, and the CLI refuses before the spawn. **Finding 5.**
- `failCardNotDone`:
  - first record-batch failure: OK report archived, `DoneCheckReport` set to its base name. Correct.
  - failure from `PersistRecoveryTerminal`: the fresh recovery record starts with an empty field, which is then set from the archive. Correct.
  - dead or stuck digest with no report: the field stays empty. Correct.
- `failBatch`, the other failure paths (secret path, correctness, amendment): the field is cleared. Correct.
- CLI `recover-batch`, rechecked done: saves, releases the lock, syncs, and builds the envelope with `rechecked`, `recovery_retry` and `warnings`. Correct.
- CLI `recover-batch`, re-failed then spawn succeeds: state is saved twice and the spawn sync commits both. Correct.
- CLI `recover-batch`, re-failed then the spawn refuses with something other than exhausted (delete-referenced, needs-fresh, rename-tool): sync is done, but the re-failure's message and warnings are dropped. **Finding 6.**
- CLI `recover-batch`, re-failed then exhausted: the reasons reach the refusal through `lastFailureClause`. Correct.
- CLI `recover-batch`, `RecoverAwait` error after a re-fail: `recheckWarnings` are lost. Minor; folded into finding 6.
- `lastFailureClause`, failed with reasons / not failed / nil digest: correct.
- `createTargetWayForward`, exhausted × droppable × signature-mismatch: matches the test table. Correct.
- `deadEndBatchError` when `recheckable` is true: the text promises a done record once a drop is made, even when HEAD moved or the finding is no droppable Create. **Finding 4.**
- `dropsUnmatchedRefusal`:
  - empty targets: returns "". Correct.
  - no plan, or a plan with no Create target: refuses. Correct.
  - misspelled target: names the closest target and its card. Correct.
  - plan does not parse: refuses with the retry way forward. **Finding 7.**
- `planCreateTargetsReader`, absent overview / stat error / parse error: branches correct; the parse-error branch feeds finding 7.
- `editDistance` with `""` against `"abc"`, `"abc"` against `""`, and equal strings: 3, 3 and 0. Correct.
- `ClosestCreateTarget`, empty input and ties: returns false on empty, and the earliest target wins a tie. Correct.
- `UnmatchedDropReasons`, nil `dropped` map: returns an empty slice. Correct.
- `UnmatchedDropReasons`, a drop for another batch's target: matched against the whole plan. Correct.
- `PostBatchChecks` with `UnmatchedDropReasons` added: reasons append only on the not-done path. Correct.
- `quotePlainFreeText` and `ParseReport`:
  - `need: a: b`: repaired. Correct.
  - CRLF line: `\s*$` strips the `\r`. Correct.
  - quotes or backslashes in the value: `strconv.Quote` escapes are valid YAML. Correct.
  - plain continuation line: the second decode fails and the first error is returned. Correct.
  - a `key: x: y` line inside a `journal: |` block, or a trailing `# comment`: text is rewritten. **Finding 8.**
  - `declared` or `built` holding `: `, or an unrelated item `- TestX: why`: not repaired. **Finding 9.**
- `validateReportFields`, signature change with an empty target or built: refused. Correct.
- `Distill` refactor, OK / NEEDS_PARENT / FAILED: same digests as before, plus `SignatureChanges`. Correct.
- `ClassifyAttribution`, two forks: lists both paths. Correct.
- `progressDigestLines` and `signatureChangesText`, multi-line reason: collapsed onto one line, and the line is placed before the batch gate. Correct.
- `digestSummaryLine`: appends signature changes. Correct.

**Findings**

1. MEDIUM, design: `internal/websterengine/recheckbatch.go:146-150` and `internal/webstercli/recoverbatch.go:256-261`.
   - When the re-check's `PostBatchChecks` returns an error other than not-done after `BindHandles` rewrote the plan and `RestampFingerprint` mutated `st` (bind error, delta error, `BatchDepartures` error at `recheckbatch.go:169-172`), the CLI returns without saving.
   - The plan on disk then carries webster's rewrite with no recorded fingerprint, so the next call refuses with `PlanEditError`.
   - The recovery terminal path guards this case with `persistPlanFingerprintRebaseline` (`webstercli/recoverbatch.go:384-390`, `cli.go:383`); the re-check path has no such guard.
   - Evidence: `runplan/postbatch.go:410-415`, `webstercli/recoverbatch.go:258-261`.

2. MEDIUM, design: `internal/websterengine/recheckbatch.go:130-137`.
   - The re-check compares HEAD only. Uncommitted or untracked files in the worktree (for example, the missing Create target written by hand) let the done-check pass, and the batch is recorded done at a HEAD that lacks them.
   - record-batch at least warns on a dirty tree; the re-check neither warns nor refuses.
   - Evidence: `recordbatch.go:555-559`, `postbatch.go:309`, where `DoneChecks` runs against `WorktreeRoot`.

3. LOW, design: `internal/websterengine/recheckbatch.go:135`.
   - record-batch tolerates a parent merge-in and records the failure at `report.HeadSHA`, which is behind HEAD; `reconcileReportHead` only adds a warning and never reassigns the head.
   - For such a batch the re-check never applies, although every way-forward text offers it.
   - Evidence: `recordbatch.go:562-568`, `recordbatch.go:624`.

4. LOW, design: `internal/websterengine/runlevel.go:1220-1222`.
   - `recheckable` checks neither HEAD against the recorded head nor that the failure holds a droppable Create.
   - So the dead-end text promises that `recover-batch` "records it done once a parent decision drops the Create target" for a moved HEAD, where the call skips the re-check and refuses as exhausted. It makes the same promise for a delete-not-done or glyph-rejected failure, which no drop clears.
   - Evidence: `recheckbatch.go:95-98`, `recheckbatch.go:135`.

5. LOW, design: `internal/webstercli/recoverbatch.go:256-261`.
   - Any non-batch-failed error from the re-check (mid-merge, an index or quarry failure in `DoneChecks`, an unreadable decision record, a plan or card edit) now refuses `recover-batch` outright, before `RecoverSpawnOrAttach`.
   - Before this change that batch would have spawned its recovery.
   - Evidence: `recheckbatch.go:127-150`.

6. LOW, design: `internal/webstercli/recoverbatch.go:284-315`.
   - When the re-check re-fails the batch and the spawn then refuses with anything other than `recovery_exhausted` (delete-referenced, needs-fresh, rename-tool-missing, audit-not-acceptable, plain error), the envelope carries only the spawn's error.
   - The new findings the re-fail recorded (including any unmatched-drop reasons) and `recheckWarnings` never reach the caller. On the `RecoverAwait` error path (line 343) `recheckWarnings` are dropped too.
   - Evidence: `recoverbatch.go:289-315`, `recoverbatch.go:342-347`.

7. LOW, design: `internal/loomcli/decision.go:1123-1126` together with `decision.go:1325-1337`.
   - A plan that does not parse comes back from `createTargets` as a plain error, and the refusal names `decisionWayRetry`. A retry cannot clear a parse failure.
   - The `--amends-plan` path handles the same case with `decisionWayPlanUnparsed` at `decision.go:1133-1134`.

8. LOW, design: `internal/runplan/report.go:322-338`.
   - When the first decode fails, the second pass rewrites every matching line, including:
     - a `need:`, `reason:` or `holds:`-shaped line inside a `journal: |` block scalar, which gets quotes and backslash escapes added to the journal text;
     - a trailing ` # comment`, which becomes part of the value.
   - The second decode then succeeds with changed text.
   - Evidence: the regex at `report.go:322` has no block-scalar context.

9. LOW, design: `internal/runplan/report.go:322`.
   - The repair covers only `need`, `journal`, `reason` and `holds`.
   - A `signature_changes` `declared` or `built` value holding `: ` (for example a Python signature `def f(x: int) -> str`) is still refused. So is an unquoted `batch_gate.unrelated` item `- TestX: why`, which the webster stencil names as free text.
   - That contradicts the file header's claim that "a free-text field … holding `: ` is read as the text it meant".
   - Evidence: `report.go:303`, `report.go:322`, `webster-body-implementer.md` diff line 30.

Tool calls:
1. Grep for `planindex` `DoneChecks` and `persistPlanFingerprintRebaseline`, to see what the done-check reads and how the recovery path persists a re-baseline. My context did not show either; the `DoneChecks` grep returned nothing, and `persistPlanFingerprintRebaseline` is at `webstercli/cli.go:383`.

I created no throwaway repositories.
