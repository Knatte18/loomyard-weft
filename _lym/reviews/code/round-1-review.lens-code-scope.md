```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the goal points of the decision record's `## Goal` (the record has no `Added after Discussion` entries).

**Decisions (goal points of the board entry)**
- G1: `--drops-create` refuses or normalises a target that matches no card's Create target, and names the closest match (issues #321/#318, Idea 1).
- G2: `recover-batch` applies a recorded drop before it re-runs the done-check, and the refusal says when a recorded drop did not match and why (Idea 2).
- G3: a verb re-runs the post-batch checks on the current head for a batch failed on a done-check finding alone, without spending a recovery (Idea 3).
- G4: the fork-count warning names the transcripts it counted, or is dropped (Idea 4).
- G5: the report parser accepts a bare scalar in `need`, or the guidance and refusal say to quote free text (#320).
- G6: the report gets a field for changed signatures that later batches and review read (#340).
- G7: the implementer stops or escalates when it will not run the old-code capture a card asks for (#343).

**Changes → decisions**
- C1: `loomcli/decision.go` (`dropsUnmatchedRefusal`, `planCreateTargetsReader`, the `createTargets` seam, help text), `loomcli/doc.go`, `runplan/createtargets.go` (`CreateTargets`, `ClosestCreateTarget`, `editDistance`), and their tests → G1.
- C2: `runplan.UnmatchedDropReasons` appended to `CardNotDoneError.Reasons` in `PostBatchChecks`, the `runplan/doc.go` line, the postbatch and createtargets tests → G2 (the "say when a drop did not match" half).
- C3: `websterengine/recheckbatch.go`, `BatchState.DoneCheckReport`, the `failCardNotDone`/`failBatch` bookkeeping, the re-check path and help in `webstercli/recoverbatch.go`, `websterengine/doc.go`, and the recheck tests → G3, plus G2's "apply the drop before re-running the done-check" half.
- C4: way-forward texts: `dropCreateStep`, `scopeClosedDropNote`, the exhausted branch of `createTargetWayForward`, the `recheckable` clause in `deadEndBatchError`, and `lastFailureClause` in the exhausted refusal. These are forced by C3 (PATTERN-refusal-way-forward: a way forward must name the new route) and by G2 (the refusal names the unmatched-drop reasons). The `TestFailCardNotDone_WayForward` rows are forced by C4.
- C5: the `audit.go` `ClassifyAttribution` warning lists the transcripts and says the verdict is unchanged, plus its test → G4.
- C6: `quotePlainFreeText` and `decodeReport` with the `ParseReport` second decode, the `report.go` header, the "double-quoted YAML string" lines in both implementer stencils, and the tests → G5.
- C7: `signature_changes` across `ReportSignatureChange`, its validation, `Digest.SignatureChanges`, the `Distill` refactor (forced), the `runplan.go` alias, the render progress line, `digestSummaryLine`, the master stencil field list and summary narrative, both implementer stencils, and the tests → G6. The Weaver stencil edits are forced: `weaverengine/strand.go` reads its report through the same strict `ParseReport`.
- C8: the baseline-capture wording in `webster-body-implementer.md` and `weaver-template-batch.md` → G7.

**Decisions → changes**
- G1 → C1.
- G2 → C2, C3, C4.
- G3 → C3, C4.
- G4 → C5.
- G5 → C6. The "better still, reject back to the agent" option is optional and not built; that is not required.
- G6 → C7, only partly built (finding 1).
- G7 → C8.

No change traces to no decision. No commit in the range carries a `Pattern-Departure:` trailer.

**Findings**

1. MEDIUM · scope · `internal/websterengine/beginbatch.go:193` (`predecessorDigestLine`), with `internal/websterengine/batchfail.go:159-166`.
   G6 asks for a signature-change field "that later batches and review read". The diff carries `signature_changes` only to the next batch: `predecessorDigestLine` renders the digest of `batches[idx-1]` alone (beginbatch.go:208-213), so the batch after that, and every later one, never sees an earlier batch's change. On top of that, `failBatch` builds the failed digest without `SignatureChanges` (batchfail.go:159-166), and the summary states that earlier attempts' entries are not merged into a recovery's digest. A change reported by an attempt that failed is lost before any later reader gets it. The only route to "review" in the diff is Master's summary narrative (master stencil lines 79-80). I did not confirm that the run's review reads that summary.

   Evidence: decision-record.md:76; beginbatch.go:208-213; batchfail.go:159-166; summary.md ("Later batches and the review then stop trusting…", "earlier attempts' entries are not merged in").

Tool calls:
1. Grepped production callers of `ParseReport`, to learn whether Weaver's report shares the strict parser (that decides whether the Weaver stencil edits are forced).
2. Grepped for readers of Webster's `summary.md`, to learn whether review consumes the Master summary (no reader outside websterengine was found).

I created no throwaway repositories.
