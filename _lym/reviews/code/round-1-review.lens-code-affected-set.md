```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. I looked for everything the diff's changes force outside the lines it touches.

**List: per change, the set found**

1. **The batch gate merges the parent** (`batchGateSpec`, `batchGateClosure`).
   - Callers `run.go:519` and `resume.go:162` are both updated. Covered.
   - The `RunDeps.MergeParent` doc and the wiring in `entries_weaver.go:72` are covered. Both already used the clean merge.
   - `PATTERN-gate-slot.md:131-135` still holds: `Verify` runs under the hold, and the site is `batchGateSpec`.
   - `implementer-spec.md:42-46` still holds.
   - `docs/overview.md:1110-1113` is updated but wrong on a conflict (finding 1).
   - `reconcileReportHead` accepts a clean merge above the report's head. Covered for an OK report left as it is.
   - `PostBatchChecks`, the reader of the rewritten `head_sha`, is not covered (finding 2).
2. **Batch stencil wording.**
   - The new text matches the cost finding's wording ("this branch lacks …, a landing"; `costMergeWayForward`).
   - The status rule and the "exactly once" exception are updated.
   - `implementer-fragment-report-fields` is unaffected, and no marker changed. Covered.
   - The digest a retry gets after a conflict contradicts the new text (part of finding 1).
3. **`FailedStep` / `failed_step` in the verify-failure record.**
   - There is one writer (`verify.go:320`). No Go code parses the file; only the fixer reads it, and its prompt still fits. Covered.
4. **`spentFixersCause`, `unfixableCause`, `verifyOutcome` docs.**
   - Callers are in `run.go` (`finishRun`). The docs and overview are updated. Covered.
5. **`FindEndedCall`.**
   - `landingshed/finalize_batchgate.go` and the import allowlist are updated, and the now-stale `output` entry is removed.
   - `verifytree/doc.go` is updated. The similar rule in `fixerrun.go:120` asks another question and is unaffected. Covered.
6. **`ShortageNote`.**
   - `closing.go` is updated. `tierrun_test.go:907` pins the text and is unchanged. Covered.
   - `run_test.go` repeats the literal (finding 3).
7. **PATTERN declarations.** None are declared, and none are missing.
8. **Commit messages.** The `Root-Cause` trailer names defects the diff changes. There are no agreement claims, figures or departures. Covered.

**Findings**

1. **MEDIUM, design. `docs/overview.md:1113`, with `internal/weaverengine/strand.go` (`batchGateClosure`).** The overview says a conflicting merge "stops the row for the run's parent", but at the batch gate it does not.
   - The terminal gate failure under an OK report becomes `verdictFailed` (`strand.go`, `classifyAttempt`). `nextAttemptRung` (`run.go:626-642`) then climbs to the next rung.
   - The row stops only after the last rung, so every remaining rung spends a session on a conflict no batch session may resolve.
   - The stencil now tells the session to report OK in this case, so the immediate `NEEDS_PARENT` stop no longer applies.
   - The next attempt's failure digest carries `BudgetAdvice`, "send the run back to merge its parent branch" (`verify.go:217-219`). The stencil says that merge is neither the session's nor its parent's.
   - Fix: stop the row for the parent when the merge did not happen, which also makes the overview true.

2. **MEDIUM, design. `internal/weaverengine/strand.go`, `reportAfterMerge`.** The re-prompt asks for the `head_sha` that `git rev-parse HEAD` "now prints", which is the parent merge commit.
   - `checkRecordable` passes that head to `PostBatchChecks`, which computes `index.Delta(StartSHA, HeadSHA)` (`internal/runplan/postbatch.go:306`). The parent's changes then count as the batch's.
   - They can appear as deviations (`postbatch.go:372`). A later card's target the parent removed can hand the batch back as `LaterTargetRemovedError` (`postbatch.go:320-327`).
   - An OK report left unchanged keeps the pre-merge head and avoids this, since `reconcileReportHead` accepts a clean merge above it (`record.go:216-250`).
   - Fix: ask the session to keep its own last commit as `head_sha` unless it commits more.
   - I read this from the code and did not run it.

3. **BLOCKING by the constraints rule, low in effect; consistency. `internal/weaverengine/run_test.go:881-883` and `:953-954`.** The new rows hand-write another module's output.
   - `shortRun` copies `internal/gatecli`'s shortage label, and `LintStep` copies its failure report and closing line.
   - `PATTERN-test-stand-ins` says a test never hand-writes another module's output and that "No change adds a stand-in this rule forbids".
   - `shortRun` also spells out `gateslot.ShortageNote`'s text instead of using the constant, against `PATTERN-code-conventions`' named-constant rule.
   - For the handler: the same form already stands in other packages' tests, such as `internal/loomshed/verifygate_rerun_integration_test.go:51`, and the `rawLog` seam predates the diff. Weigh the severity with that in mind.
   - Smallest fix: use `gateslot.ShortageNote` in the row.

**Tool calls (6)**

1. `weaverengine/doc.go`, plus searches for "batch gate" / "verify fixer" and for baseline wording. The manifest lacked the full list of docs and code that describe them.
2. Searches of `implementer-spec.md`, the stencil's users and the `ShortageNote` text, plus `gateslot/doc.go`. These were readers not yet located.
3. A search of docs, contracts and pattern files for parent-merge and cost-baseline text. The manifest had no such search.
4. Readers of `verify-gate.yaml`, the outcome table of `implementer-spec.md`, and the cost way-forward constants. My context lacked all three.
5. Remaining callers of the changed functions, plus `landingshed/doc.go`. This confirmed that none were missed.
6. `PATTERN-gate-slot.md:96-215`. My context held only its first 95 lines, and the Weaver site rules come later.

I created no throwaway repository.
