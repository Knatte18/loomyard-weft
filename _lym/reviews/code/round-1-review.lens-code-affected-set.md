```yaml
lens: code-affected-set
outcome: reported
```

Task: review what the diff's changes force outside the lines it touches (lens code-affected-set).

**Affected set, per change**

1. `decision rule` refuses at Describe without `--no-change`
   - Caller: only `decisionRuleCmd` (`ruling.go:228`). No other Go code calls the verb in-process. Covered.
   - Arbiter rulings go through `arbiterRulingRecorder`, not this verb. They close Code-Review rounds only, so they are unaffected.
   - Tests: `TestDecisionRuleVerb` and `TestJudgeRulingRow`. Covered.
   - Owning text: `loom-run-calls-spec.md:85-88`. The orch reaches it through `role-run-calls.md:8-11`, `role-review-request.md:27` and `parent-directive-run-parent.md:7-8`. These are pointers that restate nothing, as `PATTERN-one-job-text` asks. Covered.
   - Docs: verb help, `doc.go:67-68` and `docs/overview.md:1758`. Covered.
   - Refusals that send a caller to the verb and can be reached at Describe:
     - `decisionWayScopeClosed` (`decision.go:104`), from `decision add` and `replace`. Not covered, see finding 1.
     - `parentReviewWayDecision` (`parentreview.go:159`), from a late `parent-review answer`. Not covered, see finding 1.
   - Texts that send a caller to the verb from other rows: `bouncer.go:1725-1755`, `bouncerdecision.go:448`, `darnwrite.go:32`, `darn-template-write.md:69` and `darn-fragment-measurements.md:34`. They fire at Code-Bouncer or Darn-Write, so they stay right.
   - `fixerrun.go:519` fires at Finalize, where this diff changes nothing.
   - `loom-fragment-run-limits.md:19` (the parent rules on a dropped step) stays valid. At Describe the refusal itself names the flag.

2. No notice at Describe
   - Notice openings and `parent-directive-parent.md:29`: text unchanged. Covered.
   - Envelope keys `notified` and `notice_errors`: still present as empty lists. Covered.
   - `loom-discussion-spec.md:176-182`: says who writes the block and makes no claim about notices. Covered.
   - Landing's `## Rulings` section: still lists the ruling. Covered.

3. New flag `--no-change`: my search found no flag list or fixture elsewhere that needs it. Covered.

4. `JudgeRulingRow` in `loomcore`: fits `PATTERN-loom-core` (plain values, standard library only, tier0 rows). `loomcore/doc.go` lists no functions. Covered.

5. PATTERN changes: none are declared and none are forced. No `PATTERN.md` or `pattern/` text mentions rulings. The commit has no `Pattern-Departure:` trailer and needs none.

6. Stencil wording: no stencil changed.

**Findings**

1. LOW, `consistency`, `internal/loomcli/decision.go:104` (same gap at `internal/loomcli/parentreview.go:159`)
   - Summary: two ways forward still send a caller at Describe to a bare `lym loom decision rule`, which the diff now refuses there.
   - `decision add` or `replace` at Describe is refused through `scopeClosedRefusal` (`decision.go:271-276`). Its text says to record the call with `lym loom decision rule` and to file "only work the run does not do" as a board note. A late `parent-review answer` gives the same advice.
   - Following either as written hits the new refusal (`rulingrow.go:26-30`). For a call that asks for a change, the first text also points to the wrong route, since at Describe that call is a board note.
   - The caller is not stranded, because the second refusal names both routes. That keeps it LOW.
   - Fix: add to both texts that at the Describe row a change to the work is a board note, and that `decision rule` takes only a call with `--no-change`. `internal/loomcli/parentreview_test.go:58` quotes the second text and must follow.

**Tool calls (2)**
- Grep for `--no-change`/`--follow-up`, for "ruling" in the pattern, plugin and heddle texts, plus the PR-Review stencil: the manifest lacked flag fixtures, rule-document mentions and that stencil.
- Grep for "scope closed"/"closed scope" across code, contracts, docs, pattern and plugins: the manifest covered only texts that name `decision rule` literally.

No throwaway repository was created.
