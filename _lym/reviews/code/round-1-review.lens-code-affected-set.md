```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each signature, output, key, message, file shape or behaviour the diff changes, I checked what else reads it and whether the diff leaves any of it wrong.

**Per change, the set found and whether it is covered**

1. **`batchGateSpec` gains the `driftGate` and `reportPath` parameters.** Its callers are `runBatch` (`internal/weaverengine/run.go`) and `resumeAttempt` (`internal/weaverengine/resume.go`); a search found no caller outside weaverengine. Covered.
2. **`classifyAttempt` gains the `driftGate` parameter.** It has the same two callers, and both are updated. Covered.
3. **New `RunDeps.DriftGate` and `RunDeps.DriftAmendments`.**
   - Wired in `shedrecipe/entries_weaver.go:70` (`gateDrift`) and `loomcli/wiring.go` (`weaverDriftAmendments`).
   - The loomshed tests build `RunDeps{}`, and a nil `DriftAmendments` reads as none.
   - Covered.
4. **New JSON fields `AttemptState.DriftGateFailed`, `StopRecord.DriftAmendments` and `StopRecord.AwaitsDriftAmend`.** All three are `omitempty`, and `contracts/specs/implementer-spec.md` lists no `state.json` fields. Covered.
5. **Failure-digest meaning in the batch stencil ("Why this attempt exists").** Updated. Covered.
6. **New stencil paragraph: report `NEEDS_PARENT` after a drift finding reaches the worker.** The rest of the stencil and the shuttle re-prompt text were left contradicting it. Not covered; see finding F1.
7. **Weaver reset Commit seam now writes a `Run-Transition` trailer.**
   - Updated: `ResetDeps.Commit` doc, `weavercli/doc.go`, the `weavercli/reset.go` Long text, the `wiring.go` header, `wiring_integration_test.go`.
   - `docs/overview.md:455` names only the verb.
   - Covered.
8. **New behaviour: the drift entry hands its failure to the parent under `NEEDS_PARENT`.**
   - Updated: `weaverengine/doc.go`, the `classifyAttempt` doc, the `RunDeps` docs.
   - The `weaverEntry` doc comment now overclaims; see finding F2.
   - The arras recipe's Weave comment ("fails on a change nothing expects", `contracts/recipes/arras-recipe.yaml:372-373`) is still true.
9. **File-length ratchet entry for `internal/loomcli/wiring.go`.** Lowered to 1667, which matches `wc -l`. The other touched files are under 1000 lines. Covered.
10. **Re-entry refusal message.** It carries its own `way forward:` clause. As with every other `reenter` error, `Run` wraps it in `stopReason`, which appends the generic way forward. That wrapping is not new to this diff. Covered.
11. **Commit messages.** No `Pattern-Departure:` or `Loosened-Check:` trailer is present, and no assertion was loosened: the integration test only adds the trailer check. On `d1a9bc56f`, see finding F3.
12. **Declared PATTERN changes.** The directive declares none, so there is nothing to land. PATTERN-file-length and PATTERN-refusal-way-forward are met.

Outside this lens, for the scope fork: the Weave row can also be built with Webster as the implementer (`implementer_setting: arras.implementer`), and Webster gets no drift hand-off.

**Findings**

- **F1 — MEDIUM — consistency — `contracts/stencils/weaver/weaver-template-batch.md:155-157`, against `:161` and `internal/shuttleengine/gate.go:236-237`.**
  - The new paragraph tells a worker whose drift finding arrives after it ended its turn to report `NEEDS_PARENT`. A worker that already wrote its report has to rewrite it to do so.
  - The report section, which the diff left unchanged, still says the report is written "exactly once", and "Writing the report ends your work".
  - The default gate re-prompt the worker receives says "read it, fix every finding, and end your turn". The diff gives the drift entry no `Reprompt` of its own.
  - So the stencil the worker reads, and the re-prompt that brings the drift finding, both still contradict the new rule. A worker following them restores the value or leaves its OK report, and the re-prompts continue.
  - Evidence: stencil lines 155-157 and 161; `gate.go:237`; `strand.go` `batchGateSpec`, which sets only `entry.Gate`.
- **F2 — LOW — consistency — `internal/shedrecipe/entries_weaver.go:95`.**
  - The new doc line "It names the drift entry, whose failure only the run's parent settles" states the hand-off as unconditional.
  - Under an OK report the drift entry still re-prompts the attempt. Only a failure under a `NEEDS_PARENT` report goes to the parent.
  - Evidence: `strand.go` `driftGateHandedToParent` returns the non-terminal result unless the report is `NEEDS_PARENT`; the `reentry_test.go` subtest `DriftGateFailureEndsTheAttemptWithNoRepromptOnceTheReportAsksTheParent` asserts the non-terminal case.
- **F3 — NIT — consistency — commit `d1a9bc56f`.**
  - The subject "fix: read the reset commit's start trailer through the code-tip key so the test names no side token" uses a `fix:` prefix. The repository's history uses imperative subjects or `pkg:` subjects, such as `fabric: fix seven faults…`.
  - "side token" names nothing a reader of the history can resolve.
  - No written commit-message rule was found in `CLAUDE.md`, `PATTERN.md` or `contracts/specs`.

**Tool calls**

1. Grep for callers of `batchGateSpec` and `classifyAttempt` outside the engine, docs that mention the reset or the failure digest, and `RunDeps` users in loomshed. My context held only the in-engine call sites.
2. Grep of `docs/overview.md`, the specs and the `doc.go` files for the reset, needs-parent and drift. The manifest held no docs or specs.
3. Grep of `implementer-spec.md` and the arras recipe's Weave and drift lines. The spec matched the search and was not in my context.
4. Read of arras recipe lines 360-380 (the Weave row's drift comment) and a grep of `implementer-spec.md` for `state.json` fields. Needed to judge whether they went stale.
5. Grep for commit-message conventions and the last eight subjects before the base. My context held no commit-message rule.

I created no throwaway repositories.
