```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. I traced every reader, writer and describer of what the diff changes.

**Per change, the affected set found:**

1. **New field `BatchState.EarlierRenames`, JSON key `earlierRenames` (`internal/runplan/state.go:169-172`).**
   - Writers: `recoverSpawn` (recoverbatch.go:444) and nothing else. That is covered.
   - Readers: `recordedRenames` (recoverbatch.go:451-459) and `PersistRecoveryTerminal` (recoverbatch.go:857). Covered.
   - Records built without the field: begin-batch (beginbatch.go:423-442) and weaverengine (run.go:338). begin-batch is reached over a recovery record only off the Master ladder (template:147 and :193 re-begin fork records only), so covered. weaver never sets the field, and `omitempty` keeps its JSON unchanged, so covered.
   - In-place mutators that keep the field: `recordWaiting` (waiting.go:21-29) and `failBatch` (batchfail.go:139-146). Covered.
   - PATTERN-tolerant-records: the key is additive and `omitempty`, and no Go-written record refuses it. Covered.
   - No spec, doc or pattern file lists BatchState's JSON keys; my grep for sibling keys found none. Nothing is left stale.
2. **A recovery's terminal digest now lists the earlier attempts' renames (recoverbatch.go:856-857).**
   - Master progress lines (render.go:581-606): the Master template at :70-73 was updated, so covered.
   - `digestSummaryLine` and `predecessorDigestLine` (beginbatch.go:165-208) do not render renames. Not affected.
   - Master summary instruction (template:355-356, "each batch's … renames from the digest's lists") stays accurate.
   - recover-batch's JSON envelope: **not covered** (F1 below). `PersistRecoveryTerminal` rewrites `digest.Renames` through the pointer it is handed, and webstercli/recoverbatch.go:329 then :375 emits `digestFields(*result.Digest)`. The envelope's `renames` therefore now carries the earlier attempts' renames too, and the template's description of that field was not updated.
   - doc.go "Digest persistence" (doc.go:214-215) was updated. Covered.
3. **Stencil `webster-template-master.md:70-73`.**
   - The changed rule now separates deviations and departures (last attempt) from renames (every attempt), and keeps "read from the run state … needs no digest of yours". The board entry asks for no other rule change, and none is dropped. Covered.
4. **Commit messages.** I read both commits in the range. `71ab5e06a` has a `Root-Cause:` trailer naming the defect the diff removes: `recoverSpawn` dropped the prior renames and `PersistRecoveryTerminal` replaced the digest. No `Pattern-Departure:` or `Loosened-Check:` trailers are needed or present. Covered.
5. **Declared PATTERN changes:** the directive declares none, so nothing is checked.

**Findings**

- **F1.** Severity LOW, class consistency.
  - Location: `contracts/stencils/webster/webster-template-master.md:132`.
  - The "Read ONLY the digest fields" section says `renames` "lists the renames off the plan the batch reported". After this diff, recover-batch's terminal envelope carries one field set for both verbs (template:154), and its `renames` also lists every earlier attempt's renames, because `PersistRecoveryTerminal` mutates the digest the CLI then emits. The field description now understates what Master reads from recover-batch.
  - Evidence: `internal/websterengine/recoverbatch.go:857` mutates `digest.Renames` on the caller's pointer; `internal/webstercli/recoverbatch.go:329` passes `result.Digest` and `:375` emits `digestFields(*result.Digest)`; template:132 and :154 give the field description.

Tool calls:
1. Template lines 110-135, webstercli digest call sites, and spec, doc and pattern files mentioning renames: needed to find the envelope consumers and the field description my context lacked.
2. webstercli/recoverbatch.go header and lines 320-380, plus the template's recover-batch envelope wording: needed to confirm the envelope emits the mutated digest.
3. A grep of contracts, docs and pattern for BatchState JSON keys, and of tests for `earlierRenames`: needed to find any document listing the record's fields.
