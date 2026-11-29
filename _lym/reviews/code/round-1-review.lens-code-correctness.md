```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each prose rule the diff adds as the agent would carry it out, and checked it against the validator and the paths the diff names.

**List: each branch, the case I ran, and whether it is correct**

1. **Rubric, new sentence 1 (fix proposals must use the spec format, path `{{.specs_dir}}/loom/loom-final-summary-spec.md`).**
   - Ran the marker fill through `ReadRubric`. `specs_dir` is required and the base rubric already holds the marker (base lines 20 and 76), so the change adds no new way for the fill to fail.
   - The rendered path matches the deployed layout in `contracts/specs/specs_test.go:64` (`loom/loom-final-summary-spec.md`).
   - Correct.
2. **Rubric, new sentence 2 (`**Door:**` holds `one-way` or `two-way` alone, `**Blast radius:**` one word, "never prose or a list").**
   - Ran three inputs through `labelledValue` and `mergeDangerFindings`:
     - `- **Blast radius:** \`stencils\`.` passes: the list marker, backticks and final period are all stripped.
     - `**Door:** Two-Way` passes, because the door check uses EqualFold.
     - `**Blast radius:** internal/a internal/b` is refused, because `Fields` gives 2.
   - The value rule agrees with the validator. "never … a list" can be read as forbidding a list-item line, which the validator and the spec allow (`description.go:202`, spec line 45). It refuses nothing the validator rejects in substance, so I raise only a LOW.
3. **Rubric, the merge-danger bullet's new clause (the fix proposes the one word that covers what the diff can break).**
   - Ran a finding that names a list of packages: the clause steers the proposal to one token, which the validator accepts.
   - Correct.
4. **Fix step, "run `lym loom validate-description` after your last edit".**
   - Ran the verb from a fixer's cwd. `wireLightweight` sets `DescriptionPath` to `summaryparser.Path(LandingDir(location))`, which is the anchor's `_lym/landing/summary.md` (`internal/loomengine/config.go:102`). That is the file the rule names.
   - Correct in the normal case.
   - Failure path: `DescriptionTerms` fails on a broken `landing.yaml`. The verb returns an error envelope that is not findings, and its way forward is to edit `landing.yaml` with `lym config landing`, which lies outside a code fixer's write surface. The rule says only "fix every finding it reports", so it gives no instruction for a verb that errors rather than reports findings. That gap is a finding (LOW).
   - Edge case: forbidden-term findings on lines the fixer did not touch are reported too, and "fix every finding" covers them. That is the intended behaviour.
5. **Fix step, "A `fix` key that proposes text the validator refuses … is fixed differently".**
   - Ran a blast-radius finding whose premise is false (the radius already covers what the diff can break) and whose fix proposes a list of packages.
   - The disposition order at `burler-step-fix.md:33-46` puts Dispute (`premise false`) first. The new sentence at line 58 tells the fixer, without condition, to fix it differently. That skips the dispute and makes the fixer edit a correct line.
   - It also skips the deferral path: an own change that would leave the write surface is deferred, and the sentence gives no such exit.
   - The term "fixed differently" does match item 2's wording and the report's `fixed-differently` value.
   - Incorrect: the precedence conflicts with the order (MEDIUM).
6. **Header comment, the new "validate an edited change description" clause.** It matches the new section. Correct.

**Findings**

- **F1. MEDIUM, design. `contracts/stencils/burler/burler-step-fix.md:58`.**
  - Summary: the sentence orders "is fixed differently" for any `fix` key that proposes text the validator refuses. That overrides the Dispute step (`premise false`), which the disposition order decides first, and leaves no deferral exit.
  - Effect: a finding with a false premise whose proposed fix is invalid prose still gets edited, rather than disputed.
  - Evidence: `burler-step-fix.md:33-46` (order: Dispute, then Fix with your own change, then Fix as proposed) against line 58.
  - Fix: scope the sentence to the disposition step it belongs to. For example: "When the premise holds and the `fix` key proposes text the validator refuses, … mark it fixed differently". A dispute or deferral then stays open as usual.
- **F2. LOW, design. `contracts/stencils/burler/burler-step-fix.md:57`.**
  - Summary: the rule covers only findings that the validator reports. It does not say what to do when `lym loom validate-description` itself errors, for example on a `landing.yaml` load failure, which returns an error envelope.
  - Effect: the verb's way forward (`lym config landing`) lies outside a code fixer's write surface, so the fixer has no stated exit.
  - Evidence: `internal/loomcli/validate.go` (`validateDescriptionCmd`, the `DescriptionTerms` error branch).
  - Fix: add that a verb error, as opposed to a finding, is deferred in the fixer-report with the error text.
- **F3. LOW, consistency. `contracts/stencils/loom/loom-rubric-code-review.md:108`.**
  - Summary: "never prose or a list" can be read as forbidding the `**Door:**` or `**Blast radius:**` line from standing as a list item, which the spec and validator accept.
  - Evidence: `contracts/specs/loom-final-summary-spec.md:45` ("Either line may stand as a list item") and `internal/summaryparser/description.go:202` (the list marker is skipped).
  - Fix: say the value is never prose or a list of names, for example "its value one word alone, never prose or a list of names".

Tool calls:
1. grep of `LandingDir` and `summaryparser.Path`: my context showed `DescriptionPath`'s constructor call but not where it resolves.
