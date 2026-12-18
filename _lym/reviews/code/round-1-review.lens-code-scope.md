```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the Goal points of the decision record and report unrequested scope and unbuilt decisions.

**Decisions (the Goal of the decision record; it has no `Added after Discussion` entries)**
- **G1:** State the rules for changing code once each, as the report's shared texts give them: jobs 7 to 13, with rows 4 to 6 of the first table.
- **G2:** Every stencil that states one of these rules today, the arbiter's and the Bouncer's copies included, includes the shared fragment instead.

**Per change**
- **Job 7:** `loom-fragment-external-tools`, the detached-process ban moved into both `edit-directive` copies, and the includes in the Burler and landing fixers, `gatefix-frame-cold`, `webster-prefix-verify-fix-fork`, `webster-body-implementer`, `weaver-template-batch` and `darn-fragment-make-change`. The arbiter-fix and conflict copies are dropped. Traces to G1 and G2.
- **Job 8:** `gatefix-fragment-fix-rules`, `-commit-rules` and `-what-to-leave`, included by the five `gatefix-body-*` stencils and both verify-fix bodies. Traces to G1 and G2.
  - Three behaviour changes follow from merging the copies, and the report's differences list names each, so they trace to G1: Weaver's verify fixer now follows a decision notice and gets the rule on failures the report does not list; the Discussion fixer no longer gets the weaken-a-test rule; every committing fixer records a PATTERN departure as a trailer.
- **`loom-fragment-worktree-root`:** the report's job 8 puts "the working directory" in the fix rules. Webster's implementer includes the same sentence. Traces to G1 and G2.
- **Job 9:** `implementer-fragment-card` and `implementer-fragment-report-fields`, included by `webster-body-implementer` and `weaver-template-batch`, and `implementer-spec.md` names them (the report says the spec "can name the fragments"). Traces to G1 and G2, rows 4 and 5.
- **Row 6:** the `status` bullet in `weaver-template-batch` now explains why Weaver stays stricter. Traces to G1 row 6, but against the study's recommended answer to its decision 2 (finding S1).
- **Job 10:** `darn-fragment-measurements`, `darn-fragment-docs-and-commits`, both head fragments cut down, `makeChangeList` in `internal/darnengine/spec.go`, and the `darn-template-write` comment. Traces to G1.
  - Moving the commit timing from item 6 into item 3 is forced by sharing item 6 between both heads.
- **Job 11:** the `gateRuleAnswers` text in `internal/shellguard/rows.go` and the `doc.go` comment. The copies in `beam-fragment-board-tidy-upkeep`, the darn head, `weaver-template-batch` and `webster-body-implementer` are dropped. The `settings-golden.json` churn is forced: its word diff shows only the inserted gate-rule text. Traces to G1 and G2.
- **Job 12:** `fan-fragment-run` (included by `twill-directive`, `burler-fix-self-check`, `burler-cluster-fan`), `fan-fragment-dispositions` (included by `burler-step-fix`, `twill-judge-critical`) and `twill-fragment-writer-fork-resume` (included by both writer-fork parts). Traces to G1 and G2, with two gaps (findings S2 and S3).
- **Job 13:** the `engine/{claude,codex}/await-ready` blocks, included by `seat-directive-assistant-chair`, `burler-parent-consolidation`, `bouncer-fragment-parent-review` and `landing-template-describe-review`. The Bouncer's new timeout is forced by the shared block. Traces to G1 and G2.
- **Forced by the traced changes:**
  - registrations in `stencils.go`;
  - `markers_test.go` marker moves;
  - the `govalues_test.go` HeadSHA row move;
  - the `jobtexts_test.go` phrase rows, with the `isEditDirectiveCopy` refactor;
  - `jobtexts_list_test.go` entries lowered or removed;
  - the `docs/research` preamble and README entry (`PATTERN-research-preamble`);
  - the comment-lint rewrap commits.
- **Changes that trace to no decision:** none.

**Per decision**
- **G1:** built for jobs 7, 8, 9, 10, 11 and 13 and rows 4 and 5. Row 6 is only partly built (S1). Job 12 departs from the report's text (S2, S3).
- **G2:** built for every copy the report lists, except `burler-assist-cluster-fan` (S2).

**Findings**

- **S1 · MEDIUM · scope (the parent may treat it as decision) · `contracts/stencils/weaver/weaver-template-batch.md`, `status` bullet (diff 016 line 467)**
  - Row 6 is left unsettled: the diff keeps Weaver reporting `FAILED` over a batch-gate failure its cards did not cause, while Webster reports `OK`.
  - The study recommends the opposite: `docs/research/one-instruction-per-job.md`, "Decisions asked for" item 2.
  - The decision record has no decision or `Added after Discussion` entry that authorises the writer's call. Only `summary.md` "Design decisions" states it.
  - Evidence: the report's row 6; diff 017 lines 177–182 (Webster's `OK` rule kept); diff 016 line 467.

- **S2 · MEDIUM · scope · `contracts/stencils/burler/burler-assist-cluster-fan.md:23-26`**
  - The report's job 12 lists `burler-assist-cluster-fan` as a copy and proposes a marker for the fork word ("The word for a fork is a marker too, since the assistant's fan runs fresh subagents").
  - The diff leaves that stencil's own wait, write-nothing and save-reports text inline, the same steps `fan-fragment-run` holds with "subagent" in place of "fork". G2 asks every stencil that states the rule to include the shared text.
  - Evidence: report job 12 "Copies" and "One text"; the current file, lines 23–26 ("Write nothing to your report while any subagent is outstanding…", "save each subagent's final message verbatim…").

- **S3 · LOW · scope · `contracts/stencils/twill/twill-writer-fork.md` and `twill-writer-fork-gated.md`**
  - The report's job 12 shared text is "One `twill-writer-fork`, with a marker for the validator's steps, replaces the pair." The diff keeps two stencils and shares only the resume rules.
  - The pair still repeats 8 lines: `jobtexts_list_test.go` entry `twill-writer-fork + twill-writer-fork-gated: 8`.
  - The departure is explained in `summary.md`, but by no decision or trailer.
  - Evidence: report job 12; diff 010 line 112.

Tool calls: none; my inherited context held everything this lens needed.
