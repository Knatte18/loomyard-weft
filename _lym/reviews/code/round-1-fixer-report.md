---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed way forward for a plan that does not parse was decisionWayPlanUnparsed, which tells the caller to record the decision without --amends-plan; that does not clear a --drops-create refusal. A new decisionWayDropsCreateUnparsed names lym loom validate-plan and passing --drops-create once the plan parses. The rest was applied as proposed."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed-differently
    reason: "The proposal treated every error from reconcileReportHead as not applicable. Only a headMismatchError is; a failed git read comes back as a transient error naming the re-run, since silently skipping the re-check on an I/O failure would send the call to a recovery spawn for no reason."
  - id: F13
    disposition: fixed-differently
    reason: "The proposal wrapped the spawn error as err plus the re-check's error, which ends in the re-check's own recover-batch way forward and so competes with the live one. The re-check's reasons go ahead of the error instead, and an exhausted refusal, which already names those reasons through lastFailureClause, is left unwrapped. The warnings ride every refusal as proposed."
  - id: F14
    disposition: fixed-differently
    reason: "Block scalars are skipped as proposed. Values holding ' #' are not left unmatched: prose such as 'see issue #343: the flag' is far likelier than a YAML comment, and leaving it unquoted would refuse the report, which costs the recovery this parser change exists to save (record-batch archives a malformed report and re-drives the batch)."
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
---

# Fixer-report, code review round 1

Nothing was pushed, and no `_lym` record was committed.
`_lym/landing/summary.md` was edited and passes `lym loom validate-description`.
The tiers' gate over `internal/runplan`, `internal/websterengine`, `internal/webstercli`, `internal/weaverengine` and `internal/loomcli`, with `--guards`, passes after the last commit.

## Changes

Commits, in order:

- `loomcli: fix F1, F17`.
  `planCreateTargetsReader` wraps a parse failure in `errPlanUnparsed`, as `planApprovedReader` does, and returns an `*fs.PathError` as is.
  `decisionVerb` refuses an unparsable plan with its own way forward, `decisionWayDropsCreateUnparsed`.
  The fake gained `createTargetsErr`, a `TestDecisionVerb_Refusals` row asserts the refusal text, and `TestDecisionVerb_AmendsPlan` drives the reader on an absent overview, a plan and a malformed card.
- `websterengine: fix F2`.
  The dead-end way forward names what the re-check does: a clean worktree, HEAD at the failed commit or above it by parent merges, done once the checks pass.
  A `TestRun_RefusesBeforeSpawn` row builds a spent batch through a real `RecordBatch` done-check failure, so `DoneCheckReport` is set by the engine, and asserts the whole refusal.
- `webstercli: fix F3, F10, F13`.
  A re-check error other than a re-fail saves the plan-fingerprint re-baseline through `persistPlanFingerprintRebaseline`.
  A `refuse` closure reports every later refusal, the re-fail's reasons ahead of the error and the re-check's warnings in the envelope.
  `TestRecoverBatchCmd_RechecksADoneCheckFailure` drives the verb over a batch `record-batch` failed on two Create targets, with rows for a fully dropped batch, a failed sync after the save, a batch failed again with the spawn running and with the spawn refused, a refusal after the spawn, a plan edited since the failure, and (self-check) an untracked file.
- `websterengine: fix F4, F5, F6, F8, F11, F12, F14, F15, F16, F18, F19`.
  - F4, F12: `RecheckFailedBatch` calls `reconcileReportHead` at the failed head, so a clean parent merge-in is tolerated, and returns not-applicable over a dirty worktree.
    It runs its checks at the failed head, as `record-batch` does.
  - F5: `failBatch` keeps the report's signature changes, and `BatchState.EarlierSignatureChanges` carries those of earlier attempts.
    `recoverSpawn`, `BeginBatch` (a fork's re-begin too, my addition: a waiting fork's commits stand) and the waiting digest of a recovery fill it.
    `PersistRecoveryTerminal`, `RecordBatch` and `RecheckFailedBatch` list them in the done digest through `runplan.MergeSignatureChanges`.
    `reset --to batch-start` clears them with the commits that built them (`webstercli/reset.go`, also my addition).
    A `reset --to last-batch-head` row pins that it keeps them.
  - F6: `predecessorDigestLine` appends `earlier signature changes=` for the batches before the predecessor, leaving out a target the predecessor lists again.
  - F8: both stencils' baseline stop asks the parent to take the values from a run at that commit and amend the card.
  - F11: the exhausted-refusal row asserts the whole text, and the dead-prior row asserts no failure clause.
  - F14, F15: the colon repair covers `declared` and `built`, skips block scalar lines, and the stencil quoting sentences, the file header and `ParseReport`'s doc name the fields.
  - F16: the package doc's two paragraphs, and the re-check's conditions.
  - F18, F19: rows for the digest line's segment, a change two batches back, and the re-check's exclusions.
    The `FailedOnAnotherFinding` row now fails the batch through `PersistRecoveryTerminal`, so `failBatch`'s clearing is pinned.
    New rows cover a dirty worktree, an uncheckable finding, an unrendered amendment, a not-OK archived report and a merge-in.
- `weaverengine: fix F7`.
  `JournalEntry` renders a `signature change:` line per entry between the journal and the `Reads:` list, and the run summary a `Signature changes` line per batch that has some.
  Weaver's attempts that did not finish the batch carry their changes onto the record, and the done digest, and `recordDoneWithoutSpawn`, list them (my addition, the same defect as F5 in the other implementer).
- `webster stencils: fix self-check` and `websterengine: fix self-check`, described under Self-check.

F9 is in the change description only: `**Door:** one-way`, `**Blast radius:** loom`.
The same file also names the F1, F4, F5, F6, F8, F12, F14 and F15 behaviour.

### Red-checks

Each test below was run with the code it covers broken, and failed; every break was edited back and `git diff` was empty before the next step.

- `TestDecisionVerb_Refusals/--drops-create_on_a_plan_that_does_not_parse` (verb case removed), `TestDecisionVerb_AmendsPlan/PlanCreateTargetsReader_MalformedCard_WrapsErrPlanUnparsed` (wrap removed).
- `TestRun_RefusesBeforeSpawn/a_spent_done-check_failure_names_the_re-check` (re-check branch removed).
- `TestParseReport_ReadsAPlainFreeTextValueHoldingAColon/SignaturesHoldingAColon` (`declared|built` removed), `.../BlockScalarLinesKeptAsWritten` (block tracking disabled).
- `TestRecheckFailedBatch_AppliesAfterAParentMergeIn`, and the `OtherFailuresAreLeftToTheRecovery` rows `DirtyWorktree`, `UncheckableFinding`, `AmendmentToRender`, `ArchivedReportNotOK`, `FailedOnAnotherFinding` (each exclusion or the clearing removed), `HeadMovedSinceTheFailure` and `DirtyWorktree` again for the warnings.
- `TestRecheckFailedBatch_DropRecordedAfterTheFailureClearsTheBatch` (merge of earlier changes removed), `TestRecoverBatch_DigestKeepsEarlierAttemptsSignatureChanges` (failBatch's copy, the merge in `PersistRecoveryTerminal` and `recordedSignatureChanges` removed in turn), `TestSignatureChanges_ForkResumeKeepsEarlierAttempts` (both subtests).
- `TestBeginBatch_PromptFile` rows for the segment and for two batches back, `TestRecoverSpawnOrAttach/an_exhausted_failed_batch_names_the_reasons_it_last_failed_on` (`lastFailureClause` emptied).
- `TestResetCmd` (the batch-start clearing removed), `TestRecoverBatchCmd_RechecksADoneCheckFailure` rows (the `rechecked` field, the warnings, the reasons-first wrap, the save on a re-fail, and the warnings condition removed in turn).
- `TestJournalEntry/SignatureChangesBetweenJournalAndReads`, `TestRun/SummaryNamesTheSignatureChangesOfEveryAttempt` (the journal lines, the summary line and the Weaver accumulation removed).

Not red-checked: the F3 fingerprint persist, since the review asked for no test of it.

## Gate repair

The comment gate refused the round before any test ran, over comment lines I added that wrapped mid-sentence or ran past the line limit.
One commit, `websterengine: rewrap the comment lines this round added at sentence boundaries`, rewrites each at a sentence boundary and splits the one over-long line.
It touches comments only, in `runplan/state.go`, `webstercli/recoverbatch.go`, and `batchfail.go`, `beginbatch.go`, `doc.go`, `recheckbatch.go` and four test files of `websterengine`.
The tier 1 run and the guard tests over `runplan`, `websterengine` and `webstercli` pass after it.

## Self-check

Four forks returned reports, saved as `round-1-fixer-report.lens-<lens>.md` beside this file; none created a throwaway repository.

- fix-code-correctness: no findings.
- fix-consistency LOW, `webster-template-master.md:137` stale on earlier attempts' signature changes: fixed (the same finding as fix-affected-set's LOW).
- fix-consistency LOW, `webster-body-implementer.md:21` still calling the line the preceding batch's own digest: fixed.
- fix-consistency LOW and fix-proposal MEDIUM, `recordbatch.go:137` and the comment at `recordbatch.go:108` promising a re-check at HEAD: fixed, with the pin in `recordbatch_test.go` updated.
- fix-proposal LOW, a skipped re-check is silent: fixed.
  `RecheckFailedBatch` returns a warning for a dirty worktree and a moved HEAD, and the verb carries it on every refusal.
  Rows pin the warning in the engine test and in the CLI test.
- fix-proposal LOW, `reset --to report-head` and `--to last-batch-head` keep the signature changes: disputed, `every fix worse`; see Disputed.
- fix-affected-set LOW: the same stencil finding as above, fixed.

## Disputed

- Self-check fix-proposal LOW (reset targets other than batch-start), ground `every fix worse`.
  `last-batch-head` resolves to a recorded terminal head, and `recordedTerminalHead` counts a failed batch's head (`internal/websterengine/reset.go:305-307`), so the commits of a failed batch can stand after that reset and its signature changes with them.
  `report-head` keeps the batch's own commits.
  Clearing there would drop changes whose commits remain, and no cheap test tells which batches' commits the reset kept.
  `EarlierRenames` and `EarlierBatchGates` are kept by the same targets (`internal/webstercli/reset.go:163-168` clears only the recovery count and start).

## Deferred

Nothing.

## Rulings

No parent ruling reached me.

## Observations for the parent

Not part of the review.
`--drops-create` and the "as the card spells it" wording match a plan's parsed refs, which carry the plan's root and a trailing `#` (`backend/internal/only/new.go#` for a card that writes `internal/only/new.go`).
The refusal names the closest parsed spelling, so a parent can still pass it, but the wording over-promises a card's raw text.
That wording is in `loomcli/decision.go`, `websterengine/recordbatch.go` and the change description; I left it as the review did.
