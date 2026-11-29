---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/websterengine/batchfail.go#failBatch
    summary: An attempt failed for an unrendered amendment after PostBatchChecks succeeded has had its renames applied to the later cards, but failBatch writes a failed digest with no renames, so every later recovery's persisted digest omits them.
    fix: "Add a `Renames []ReportRename` field to `failBatchInput` (internal/websterengine/batchfail.go) and have `failBatch` set it as `Renames` on the failed `Digest` it builds. Pass it only at the two amendment-failure call sites that run after a successful `runplan.PostBatchChecks`: `PersistRecoveryTerminal` (internal/websterengine/recoverbatch.go, the `len(amendedReasons(bs)) > 0` branch) with `Renames: digest.Renames`, and `RecordBatch` (internal/websterengine/recordbatch.go, the same branch) with `Renames: report.Renames`. `recordedRenames` then carries them unchanged, since it already merges a non-waiting prior digest's renames, and the progress trail still skips a failed digest (render.go). Replace the summary's design-decision bullet \"A failed digest, written when a recovery's report is rejected, lists no renames, as before\" (_lym/landing/summary.md) with the new rule: a failed digest lists the renames the pass applied before the failure. Add a step to `TestRecoverBatch_DigestKeepsEarlierAttemptsRenames` (internal/websterengine/recoverbatch_test.go): a recovery reporting a rename that fails on an amended card accepted mid-run, then a done recovery whose persisted digest still lists that rename and the earlier ones. The fixture's way to amend a card mid-recovery is unverified: TestRecoverBatch_AmendedCards in the same file shows how it is done."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/webster/webster-template-master.md:132
    summary: The digest-field description says `renames` lists the renames the batch reported, but recover-batch's terminal digest now also lists every earlier attempt's renames, as line 73 says.
    fix: "In contracts/stencils/webster/webster-template-master.md:132, change the opening of the `renames` sentence to: `renames` lists the renames off the plan the batch reported, each with its reason, and on a `recover-batch` digest every earlier attempt's renames too, an old glyph two attempts renamed listed once; keep the rest of the sentence."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/websterengine/recoverbatch_test.go#TestRecoverBatch_DigestKeepsEarlierAttemptsRenames
    summary: No test pins that a waiting digest's renames stay out of EarlierRenames; dropping the DigestStatusWaiting check in recordedRenames passes every test.
    fix: "Add a case to TestRecoverBatch_DigestKeepsEarlierAttemptsRenames (internal/websterengine/recoverbatch_test.go): a recovery whose report is `status: NEEDS_PARENT` with a `need` and one rename, then a resume through driveRecoverBatch with RecoverDeps.Answer set and a done report with no renames, asserting the persisted Digest.Renames equals the earlier attempts' renames alone, without the waiting rename. Set the answer the way the file's existing waiting-recovery tests do; which helper they use is unverified."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/websterengine/state_test.go#TestState_RoundTrip
    summary: No test checks that the new EarlierRenames field survives SaveState and LoadState, which the field must across the unleased wait between spawn and terminal persistence.
    fix: "In TestState_RoundTrip (internal/websterengine/state_test.go), set `EarlierRenames: []websterengine.ReportRename{{Old: \"internal/foo#Parse\", New: \"internal/foo#ParseFlags\", Reason: \"collides\"}}` on batch 2's recovery record in `want`, so the existing round-trip comparison covers it."
---

### [MEDIUM] An amendment failure after the pass loses that attempt's applied renames

**Location:** `internal/websterengine/batchfail.go#failBatch`, reached from `internal/websterengine/recoverbatch.go:830` and `internal/websterengine/recordbatch.go:609`.

**Issue:** Both amendment-failure branches run after `runplan.PostBatchChecks` has returned without error.
By then, drift detection has rewritten the later cards with the attempt's reported renames (`internal/runplan/postbatch.go:453`).
`failBatch` then replaces the digest with a failed one that has no `Renames` (`batchfail.go:141-146`).
The next spawn's `recordedRenames` merges only `prior.EarlierRenames` with that empty list (`recoverbatch.go:455-458`),
so the renames the pass applied reach no later digest.
This is the defect the task removes, left open on one path.
It also contradicts the Master template's new line 73, "the renames are every rename its attempts recorded",
and the summary's claim that a failure keeps the earlier renames.
The other failure paths are correct: the suspect-path, card-not-done and blocking-bind failures all return before drift detection rewrites a card.
The code-tests lens also raised a missing test for a failure between two recoveries; it is folded into this finding's test step.

### [LOW] The digest-field description of `renames` understates a recovery's digest

**Location:** `contracts/stencils/webster/webster-template-master.md:132`

**Issue:** `PersistRecoveryTerminal` rewrites `digest.Renames` through the pointer the CLI then emits as recover-batch's envelope,
so the `renames` Master reads from a recover-batch call now holds every earlier attempt's renames.
Line 132 still describes the field as the renames "the batch reported", which disagrees with line 73 of the same template.

### [LOW] The waiting-digest exclusion has no test

**Location:** `internal/websterengine/recoverbatch_test.go#TestRecoverBatch_DigestKeepsEarlierAttemptsRenames`

**Issue:** `recordedRenames` leaves a waiting digest's renames out, since no post-batch pass applied them (`recoverbatch.go:455`).
The new test only drives stuck and done steps, so removing that branch changes no test's outcome.

### [LOW] The new record field's persistence has no test

**Location:** `internal/websterengine/state_test.go#TestState_RoundTrip`

**Issue:** In production, the spawn's record is saved and reloaded under the lease before `PersistRecoveryTerminal` reads `EarlierRenames`.
The new test keeps the state in memory between the phases, and `TestState_RoundTrip` seeds no `EarlierRenames`,
so a tag or rewrite that drops the key would pass every test.

## Rejected

- Merge danger, the `two-way` door against the new `earlierRenames` key in state.json (handler check, raised by no lens): the key is additive and `omitempty`.
  `internal/state` keeps unknown keys on rewrite, so an older binary reads and preserves it, and reverting the change only reverts to the old digest contents.
  The call holds, and the `webster` blast radius covers the only behaviour that changes.
- `mergeRenames` dropping an earlier `A→B` when a later attempt renames `A→C`: this is the board entry's rule, "whose `Old` is not already listed", and the template states it, so it is not a defect of the diff.
