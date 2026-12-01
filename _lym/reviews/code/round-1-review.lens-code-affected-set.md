```yaml
lens: code-affected-set
outcome: reported
```

Task: the affected-set lens. For each change in the diff, check every caller, test, doc, rule document and commit trailer that reads or describes it.

**Per change, the set found and whether the diff covers it**

1. **Batch wait leaves out runs at or before their last review row** (`runsDue`, `pastLastReview`, `GatherRun.LastReviewRow`).
   - Its only producer is `loomcli/landinggather.go` `readGatherRun`: covered.
   - Described in:
     - `landingshed/doc.go`, the `gatherBatch` and `runsDue` doc comments, and the `Finalize` method doc in `finalize.go`: covered.
     - `template.yaml` `batch_wait_min` and `pattern/PATTERN-landing.md` Gather: covered.
     - `docs/overview.md:1456`, `contracts/orchrole/role-landing-halts.md`, and the darn, hardener, jacquard and sampler recipe comments: covered.
     - `landingshed/config.go:82-85`, the `BatchWaitMin` field doc: **not covered** (F1).
   - `pattern/PATTERN-daemon-wakeups.md:33` covers only the wait's wake cadence, which the diff leaves alone: unaffected.
2. **`loomrecipe.LastReviewRow`** (new).
   - Callers: `readGatherRun`, and its test in `names_test.go`: covered.
   - The review-segment notion matches `EntryNumbers`: consistent.
3. **Landing wait record** (`landingwait` package, `landing-waits.json`, `Finalize.recordWait`, `parentGuard.onWaitEnd`).
   - Writer: `Append` through `state.UpdateJSON`, its lock path through `lock.TrackedFileLockPath`. This fits `PATTERN-tolerant-records` and `PATTERN-lym-files`: covered.
   - Sole parser: listed in `pattern/PATTERN-sole-parsers.md`: covered.
   - `Deps.RecordsDir` doc: covered.
   - `docs/overview.md` module tree: covered.
   - Import allowlist in `landingshed/seam_enforcement_test.go`: covered, and the `Loosened-Check` trailer on a79d988d8 names it.
   - Import allowlist in `reportengine/seam_enforcement_test.go`: widened in 45f8bc345, and no trailer names it (F2).
   - `PATTERN-run-records` covers only friction notes, usage records and project records, so this record does not fall under it: n/a.
   - The report reads it through `LoomDurableDirRel`, the same relative form `parentReviewDirRel` already uses: consistent with `PATTERN-cwd-resolution`.
4. **New wait kinds `landing_batch`, `lock_queue` and `parent_lock` in `timingWaitKinds`.**
   - Read by `netWaits`, `timeRun`, `bucketRuns`, and the run and bucket tables in `timingmarkdown`. All of them range over `timingWaitKinds`: covered.
   - `reportengine/doc.go`: covered.
   - The `reportcli/timing.go` help speaks of waits in general: unaffected.
5. **New run state `finished` and the rename of `selectInFlight` to `selectPairRuns`.**
   - `phaseMedians` keeps landed runs only: covered.
   - `cost.go:128` counts landed runs only: unaffected.
   - The run table in `timingmarkdown` shows the state column as is: covered.
   - The `in flight: N` summary line in `timingmarkdown` counts in-flight runs only, which is still accurate.
   - `movedOnBy` and `runAttempts` treat a finished run on the landed path, which fits a run that has ended: consistent.
   - `reportengine/doc.go` and the `ComputeTiming` doc: covered.
   - The `reportcli/timing.go` help already says "the finished ones and the ones in flight": covered.
   - No reference to the old name `selectInFlight` remains.
   - No script under `docs/` reads the state value.
6. **Declared PATTERN changes:** the directive declares none, so nothing applies.
7. **Commit trailers:**
   - `Root-Cause` on 0bded591c names the defect its diff removes, the classification in `selectInFlight`: holds.
   - `Loosened-Check` on a79d988d8: see F2.

**Findings**

- **F1.** LOW · consistency · `internal/landingshed/config.go:82-83`
  - Summary: the `BatchWaitMin` field doc still says the batch wait waits for "the other runs on its parent at Finalize or estimated to reach it within those minutes". It leaves out the new rule that only a run past its recipe's last review row is waited for. Every other description of `landing.batch_wait_min` gained that rule in this diff.
  - Evidence: `config.go:82-85`, read through `sed`, compared with the `template.yaml` and `PATTERN-landing.md` hunks of the diff.
- **F2.** LOW · consistency · `internal/reportengine/seam_enforcement_test.go:34`
  - Summary: commit 45f8bc345 adds `internal/landingwait` to this package's import allowlist, a limit in a test that exists at the review base.
    The one `Loosened-Check` trailer, on a79d988d8, names `TestToldGeometryInvariant_AllowlistOnly`, and its cause covers only landingshed's `finalize.go`, `finalize_gather.go` and `parentguard.go`.
    reportengine's test of the same name is widened with no trailer naming it.
  - Evidence: diff piece 008 line 946, `git log` of both seam files over the range, and the commit message of a79d988d8.

Tool calls:
1. `grep` for `batch_wait_min` and "estimated to reach" across the repository, for `in-flight` state readers, for `parentReviewDirRel`, for the `PATTERN-run-records` background, and for `LoomDurable` in the PATTERN backgrounds. Reason: the manifest did not list every describer of these keys and names.
2. `grep` in `config.go`, `keynames.go` and `PATTERN-daemon-wakeups.md` for the batch wait key, and for landing wait mentions in the docs. Reason: the first search named these files, and their content was not in context.
3. `grep` for leftover uses of `selectInFlight`, `sed` of the `config.go` `BatchWaitMin` doc, and `git log` of both seam enforcement files with their test names. Reason: needed to confirm F1 and which commit widened each allowlist, for F2.
