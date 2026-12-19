# Card 4 — audit-rules

**Create:**
- `internal/webstercore/audit.go`
- `internal/webstercore/audit_test.go`
- `plan:internal/webstercore#AuditEvidence` -> `type AuditEvidence struct`
- `plan:internal/webstercore#AuditVerdict` -> `type AuditVerdict struct`
- `plan:internal/webstercore#JudgeAuditAcceptance` -> `func JudgeAuditAcceptance(e AuditEvidence) AuditVerdict`
- `plan:internal/webstercore#RecordsSideClass` -> `type RecordsSideClass int`
- `plan:internal/webstercore#ClassifyRecordsSide` -> `func ClassifyRecordsSide(onRecords, clean, keptFriction bool) RecordsSideClass`
- `plan:internal/webstercore#AcceptHeadFacts` -> `type AcceptHeadFacts struct`
- `plan:internal/webstercore#AcceptHeadStep` -> `type AcceptHeadStep int`
- `plan:internal/webstercore#StepAcceptHead` -> `func StepAcceptHead(f AcceptHeadFacts) AcceptHeadStep`
- `plan:internal/webstercore#RestoreStep` -> `func RestoreStep(head string, paths []string) string`
- `plan:internal/webstercore#RecordsRestoreStep` -> `func RecordsRestoreStep(base string, paths []string) string`
- `plan:internal/webstercore#TestAuditRules` -> `func TestAuditRules(t *testing.T)`

**Edit:**
- `internal/websterengine#AcceptPendingAudit`
- `internal/websterengine#reconcileAcceptHead`
- `internal/websterengine#splitRecordsSidePaths`
- `internal/websterengine#restoreStep`
- `internal/websterengine#recordsRestoreStep`

**Extends:**
- `internal/webstercore/doc.go`

**Uses:**
- `internal/websterengine/doc.go`
- `internal/websterengine#recordsSideStatus`
- `internal/websterengine#uncheckableReason`
- `internal/websterengine#contractDeleteClause`
- `internal/websterengine#planPathClause`
- `internal/webstercore#WayForwardSteps`

**After:**
- `1-core-leaf`

**Intent:**
Move audit acceptance and the records-side evidence (D2, the suspect-path evidence and audit acceptance family) into `internal/webstercore/audit.go`, with no change of behaviour or words.

The classification of a suspect path against a commit, `runplan.CheckSuspectPaths`, `runplan.RunEvidenceBases` and `runplan.CheckRecoveredSuspects`, is `internal/runplan`'s, a lower package `weaverengine` shares, so it stays there with its callers (Scope's Out list, overview's Shared Decisions).
What moves is `websterengine`'s own reading of what those return.

- `AuditEvidence` holds what `AcceptPendingAudit` has read when it decides: whether any finding is pathless, the differing plan paths and git paths,
  the unverifiable paths each with the reason `uncheckableReason` gave (empty meaning no batch head), the changed records-side paths and the kept friction notes,
  the rendered contract-delete clause of the uncleared contract files (empty for none), whether a contract file was absent,
  the last batch head, the records base, and the rendered plan-path clause.
  `JudgeAuditAcceptance` returns accept, with the absent-contract flag, or the refusal's parts in today's order and words,
  each way forward rendered through `WayForwardSteps`, `RestoreStep` and `RecordsRestoreStep`.
  `AcceptPendingAudit` keeps every read and its order, then wraps the joined parts in `ErrAuditNotAcceptable` as today.
  `restoreStep` and `recordsRestoreStep` return the core functions' text.
- `ClassifyRecordsSide` maps a path's records-side status to rest, clean, changed or kept; `splitRecordsSidePaths` keeps its reads and reads `isKeptFrictionNote` only for a changed path, as today.
- `AcceptHeadFacts` holds the first reconcile's outcome (accepted, mismatch or read error), whether a fixed base and fixed head are recorded,
  whether the fixed head equals the last head, whether both exist once read, and the outcomes of the fixed-base walk and the fixed-head reconcile once made.
  `StepAcceptHead` returns accept, the next read or walk due, or the refusal over the first mismatch; `reconcileAcceptHead` drives it in today's order, and a read error is returned as is.

`internal/webstercore/audit_test.go` holds `TestAuditRules`, a tier0 table whose rows build evidence by hand and assert accept or the refusal's parts by kind and the verb each way forward names, from literals:
every path matching, a differing git path naming `git checkout <head>`, a differing plan path naming restore-plan, an unverifiable path with and without a reason, a pathless finding,
a changed records-side path, a kept friction note, an uncleared contract file, an absent contract file accepted,
and the head route through clean merges, through the verify gate's fixed range, and refused.
They hold the rules of `suspect_test.go`'s `TestAcceptPendingAudit_*` tests and of `auditledger_test.go`'s `TestAcceptPendingAudit_RefusesPathlessFinding`;
the engine's bracket flow keeps the reads they rest on over real git.
The table adds under 0.1 seconds to one tier0 run.

**ImpactSummary:** `AcceptPendingAudit` and three helpers delegate their decisions to core functions; the exported signature, the sentinel and the words are unchanged, so `accept-audit`, `recover-batch` and archive callers are untouched.

**Commit:** 4: Move audit acceptance into webstercore
