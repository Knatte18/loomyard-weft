```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points, and each goal point to the changes that build it.

**Decisions** (decision record alone; the record has no `Added after Discussion` entries)
- **G1:** State once each the rules writers and reviewers share, as the study's shared texts give them: jobs 1–3, 5, 6, 20, 21 and row 10.
- **G2:** Every stencil that states one of those rules today includes the shared fragment instead.

**Per change**
1. **Run limits.** New `loom-fragment-run-limits`, included by the discussion, plan and darn writers, the sampler, the three rubrics, `burler-review-format` and the arbiter; their old copies removed. Traces to G1 and G2 (jobs 1–3).
2. **Description rules in the spec.** The final-summary spec gains `## Content`, a beam section and the title-cap and body lines in its validation list. The describe, describe-review and beam-describe stencils, `role-beams.md`, the darn writer and the code rubric now point at it. Traces to G1 and G2 (job 5, row 10).
3. **The `lym loom description-rules` verb.** Covers `descriptionrules.go`, the `cli.go` pre-run skip and `AddCommand`, `doc.go`, `specs.LoomFinalSummarySpecName` and `docs/overview.md`. Traces to G1: job 5 asks for this verb. The pre-run skip, the constant and the docs are forced by it.
4. **Read-only allowlist entry.** `internal/shellguard/readonly.go` lets `description-rules` through the read-only lym row. It traces to no decision, and the verb does not force it (finding S1).
5. **Tooling-names include.** `landing-template-conflict` and `loom-fragment-arbiter-fix` include `loom-fragment-tooling-names`. Traces to G2: job 5's one-text plan names both. The switch to `stencilstore.ReadForEngine` in `internal/mergeresolve/spec.go` is forced so the include resolves.
6. **Card rules.** New `loom-fragment-card-claims`, included by the cards block and the Plan-Review rubric. Traces to G1 and G2 (job 6).
7. **Rename mechanic.** New `loom-fragment-rename-mechanic`; `loom-plan-spec` now names it. Traces to G1 (job 6).
8. **"What a card is".** The format block gains the stencil-card test sentence, and the plan spec points at the block. Traces to G1 (job 6).
9. **Bug entry's record.** The discussion writer and its rubric now point at the discussion spec's "A bug entry's record". Traces to G1 (job 6's Discussion pair).
10. **Design write limits.** New `loom-fragment-design-write-limits`, included by the discussion writer and the raddle agent. Traces to G1 and G2 (job 20).
11. **Lookup brief.** The `subagent-lookups` engine blocks (claude and codex) take over the brief sentences, which the three writers drop. Traces to G1 (job 20, second paragraph).
12. **Raddle field forms.** The raddle stencil defers each field's form and checks to `raddle-proposal-spec`. Traces to G1 (job 21).
13. **Guard tests.** Covers the `jobPhraseRows` rows, `repeatedLineList` drops, the `rubric_test` seeding, the `markers_test` heading move, the `stencils.go` registrations and the describe-review opening rewording. All forced by changes 1–12 under `PATTERN-one-job-text`; the record names the phrase rows.
14. **Study records.** The study's preamble and its index entry. Forced by `PATTERN-research-preamble`.

**Per decision**
- **G1:** built by changes 1, 2, 3, 6–12.
- **G2:** built by changes 1, 2, 5, 6 and 10.
- **Remaining copies outside the stencils** are not missing scope:
  - The board skill's config and sandbox-hub lines (`plugins/ly/skills/board/SKILL.md:151-156`) sit in a skill, not a stencil, and the study leaves them to a later task.
  - The orch side of job 3 (`role-run-calls`, `autonomy-kind-run-post`) belongs to task 5 of the study.
  - The summary line in `loom-rubric-code-review-brief:49` falls under the study's "Alike, and better left apart".

**Findings**
- **S1 — LOW, class `scope`, `internal/shellguard/readonly.go:35`.** The diff adds `description-rules` to the read-only lym row's `loom` subcommands, and nothing asks for it.
  - The board entry and the study ask only for a verb the orch and the describe stencils run.
  - The read-only switch is set only by the autonomy answerer (`internal/autonomyengine/answerer.go:142`, `ReadOnly: true`), and no text the diff points at the verb runs in that session. The describe, describe-review and beam-describe sessions and the orch are not read-only.
  - The commit message's "read-only sessions may run it" and the change description's "so it needs no run" give no goal point this builds.
  - Fix: remove the entry and restore the comment line at `readonly.go:26`, or name the read-only reader that needs the verb in the change description's design decisions.

Tool calls: none. Created no throwaway repository.
