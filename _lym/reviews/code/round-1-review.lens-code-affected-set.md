```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches.

**Per change, the affected set I found:**

1. **`Runner.start` (`run.go:650`, `run.go:679`): the carry-over block and the notice are now gated on the launched spec's `ResumeSessionID`.**
   - Covered: `launch` still writes `carried` into run.json (`run.go:796`), and the diff updated its doc (`run.go:713`).
   - Covered: `resumeInterrupted`'s own refusal of a caller-set resume (`crashresume.go:64`) is unchanged and agrees with the new gate.
   - Covered: the interrupted-resume tests (`crashresume_test.go` rows "a resumed run keeps its carried instructions out of the prompt…", and `TestStart_FailedResumeRetriesAsAFreshSession`) are unaffected.
   - Covered: `TestStart_CarryOverSurvivesAStartRetry` takes a fresh path and is unaffected.
   - Covered: no other shuttleengine test asserts `carryOverBlock` on a resumed path (grep of `run_resume_test`, `refusedresume_test`, `startup_test`, `run_test`, `gate_test`, `accountrelaunch_test`).
   - Covered: `relaunchForReprompt` (`relaunch.go:48`) and `relaunchSpec` (`accountrelaunch.go:338`) do not go through `start`, so the change does not reach them.
2. **The callers that set `ResumeSessionID`, and the behaviour they now see.**
   - Covered: orchcli `resumeOrch` (`start.go:941`). `startedSession.Carried` (`start.go:183`, `start.go:206`) is read only by `freshLaunchNote` (`start.go:876`, `start.go:986`), and only on the fresh `abandoned` path, where the prompt still carries the block. `start_test.go:1580` fakes `Carried` and is unaffected.
   - Covered: landingshed `ensureSession` (`prsession.go:77`) and loomshed `ensureSession` (`samplersession.go:218`) use the spec only to resume. Neither reads `CarriedInstructions`, and neither relied on the block.
3. **Doc comments the diff changed (doc.go:300–302, run.go:713, run.go:1210–1211, rundir.go:178).**
   - Covered: each matches the code. A resumed start appends no block and sends no notice, and its record keeps the carried instructions. This holds for a caller-set resume and for an interrupted resume.
   - Covered: no other doc, stencil, spec or pattern file states the old rule. I grepped `contracts/`, `docs/*.md`, `pattern/`, `plugins/` and `PATTERN.md`. The "carry-over block" hits in `contracts/` belong to the unrelated decision-record carry-over, and `docs/overview.md:718` describes a session that carries nothing. Neither is touched by this diff.
4. **Commit messages and departures.**
   - Covered: the `Root-Cause:` trailer names the source defect. The block was skipped only when `resumeInterrupted` took the start, and the diff removes that defect at `run.go:650` and `run.go:679`.
   - No `Pattern-Departure:` or `Loosened-Check:` trailer is needed. For every existing row, `carriedIntoPrompt` reduces to the old `len(tt.want) > 0` because their `resumeSessionID` is empty, so no assertion is loosened.
5. **Declared PATTERN changes:** the directive declares none, so there is nothing to check.

**Findings:** none.

Tool calls:
1. Grep of the stencil, spec, specs and PATTERN.md paths for carry-over wording, because the manifest had no stencil or spec search.
2. Grep of plugins, contracts, docs and pattern for operator-instruction wording, because the first search found the root layout but no hits.
3. Read of the contract hits, an orch/shuttle stencil grep, and the list of test files that name `CarriedInstructions` or `ResumeSessionID`, because the manifest lacked any tests outside the ones it listed.
4. Grep of those test files for carry-over assertions on a resumed path, plus the `Carried` uses in orchcli `start_test.go`, because none of them were in the manifest.

I created no throwaway repositories.
