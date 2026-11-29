```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens on the diff (`fffe619a9`). I found nothing outside the touched lines that the diff leaves wrong.

**Per change, the set found and whether it is covered**

1. **`burler-step-fix.md`, the new `## Change description rule` section and the updated header comment.**
   - The header comment now lists "validate an edited change description". Covered.
   - Its consumer, `composeFixPrompt` (`internal/burlerengine/prompt.go:195-196`), reads the stencil whole through `stencilstore.ReadSet`. No engine variant of the file exists (the burler stencil listing). The section adds no marker, so the `stencil.Fill` required-marker contract is unchanged. Covered.
   - The `stencils.go` registry entry `{"burler-step-fix", &amp;BurlerStepFix}` (`contracts/stencils/stencils.go:1007`) is unchanged. Covered.
   - `internal/burlerengine/doc.go:97` describes the fix step only generically and lists none of its sections. Covered.
   - The verb the rule names exists and runs from the worktree. It is in the lightweight-verb list (`internal/loomcli/cli.go:362`). It reads `c.env.DescriptionPath = summaryparser.Path(loomengine.LandingDir(location))` (`internal/loomcli/wiring.go`). Covered.
   - PATTERN-refusal-way-forward says no stencil may name a step the agents' settings deny. No shellguard, shuttleengine, heddle or contracts settings row refuses `lym loom validate-description` (grep: no match). Covered.
   - Write surface and `_lym` rule: `_lym` is a symlink into the weft worktree, so editing `summary.md` runs no git against `_lym` (`burler-step-fix.md:104-109`). The source-scope commit rules (`prompt.go:357-371`) do not reach it either. Covered.
   - Wording against the dispositions: "is fixed differently" matches disposition 2 at `burler-step-fix.md:43-44` and the `fixed-differently` value at line 88. Covered.
   - Every fixer gets the rule, but overlay fixers cannot reach `summary.md` (`prompt.go:378-380`), and the rule is conditional on editing it. Covered.

2. **`loom-rubric-code-review.md`, the change-description bullet's two added lines.**
   - `{{.specs_dir}}/loom/loom-final-summary-spec.md` matches the deployed layout (`contracts/specs/specs_test.go:64`) and the existing use at `contracts/stencils/darn/darn-template-write.md:75`. `ReadRubric` already requires and fills `specs_dir` (`internal/shedadapters/rubric.go:53-54`), and the base rubric already carries the marker (base lines 20 and 76). Covered.
   - "`one-way` or `two-way` alone" and "one word alone" match `mergeDangerFindings` (`internal/summaryparser/description.go:136,143`) and the spec (`loom-final-summary-spec.md:38-48`). What the validator also tolerates (case, backticks, a trailing period, a list item) is not contradicted by the wording. Covered.
   - Consumers are the Code-Bouncer and Code-Burler-Review rows in darn, jacquard and sampler, all through `ReadRubric`. No test asserts the rubric's prose (`lym gate test ./contracts/stencils` passed: 126 passed, 0 failed). Covered.
   - The rubric's banner (`loom-rubric-code-review.md:1-7`) says the file "carries no top-level stencil markers", which is false. It was already false at the base, so the diff introduces nothing new. This is noted only, not raised as a finding.

3. **`loom-rubric-code-review.md`, the merge-danger bullet's blast-radius clause.**
   - The `fix` key for a blast-radius finding must name one word, which agrees with `description.go:143` and spec line 42. Covered.
   - The hardener's `harden-rubric-review` has no such bullet (grep of rubric stencils for Door/Blast: only the code-review rubric). It is not forced by this change and is outside the record's scope. Not needed.

4. **The commit message and its trailers.**
   - `Root-Cause:` names the missing format and validator references, which is the defect the diff removes. Covered.
   - No `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed. No PATTERN changes are declared, so none had to land.

**Findings**

None.

**Tool calls**

1. Grepped docs, specs, PATTERN files and `burlerengine/doc.go` for descriptions of the fix step, plus guard rows for `lym loom`. My context had no search for documents that describe the fix step's sections.
2. Grepped `burlerengine/doc.go`, the guard and settings packages, and the `stencils.go` registry entry. I needed to confirm no guard denies the verb and that the registry is unaffected.
3. Grepped contracts settings and yaml for denies, and the other fixer and self-check stencils for Door/Blast/validate wording. My context had not checked the agent-settings deny rows or the sibling fixer stencils.
4. Read the rubric's header banner and searched the fixer template and burler doc for change-description mentions. My context lacked the rubric's banner and the fixer template's references.
