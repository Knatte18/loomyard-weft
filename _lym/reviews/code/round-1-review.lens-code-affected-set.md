```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced what each change in the diff touches outside its own lines.

**Per change, the set found, covered or not**

1. **New fragment `loom-fragment-test-economy.md`, its registry entry and its doc comment.**
   - Registered in `stencils.go`. Covered.
   - `markers_test.go` row. Covered.
   - Burler `fixStepIncludes` map. Covered.
   - Darn reads it through `ReadForEngine`, so the plain include resolves. Covered.
   - Plan writers read it through seatengine `ReadSet`. The fragment has no include of its own, so `validateStencil` passes. Covered.
   - The header claim "every brief that writes, plans or fixes tests includes it" does not hold for these briefs, which include the sibling fragments but not this one. **Not covered (F2).**
     - `webster-body-implementer.md:107-109`
     - `weaver-template-batch.md:116-118`
     - `webster-body-verify-fix.md:49-51`
     - `weaver-body-verify-fix.md:46-48`
     - `gatefix-body-darn.md` and `gatefix-body-guards.md`
     - `landing-template-fixer.md:46-48`
     - `sampler-template-agent.md:54-56`
   - The header claim "every rubric that judges tests points at its path" does not hold for `burler-fix-check-rubric.md:22-26` or `harden-rubric-review.md:114-118`. **Not covered (F2).**
2. **Rubric passages replaced by pointers (plan, code, discussion).**
   - `ReadRubric` fills `stencils_dir`. Covered.
   - The twill raw-path readers already met `{{.stencils_dir}}` in the plan and discussion rubrics before this diff, at the plan rubric's symmetry note and discussion line 85. Nothing new.
   - The constructor-only sentence the plan rubric dropped now stands in the fragment. Covered.
   - Copies of the rule outside these rubrics are left in place. **Not covered (F3).**
3. **Plan-cards block now points at the heading.** All three templates that include the block now include the fragment. Covered.
4. **Bug-entry passage and the burler fix step use "below".**
   - Darn renders `{{.bug_entry}}` above the fragment include, so "below" resolves. Covered.
   - In `burler-step-fix.md` the reference is at line 58 and the include at line 148. Covered.
5. **`PATTERN-test-speed.md` background and the `PATTERN.md` index line.**
   - `PATTERN-test-speed.md:310` links `#test-economy`, and the anchor still exists. Covered.
   - `PATTERN-refusal-way-forward.md:11` defers to `refusal-spec`, which still restates the rule. See F3.
   - `internal/lenses/config_test.go:460` asserts the code-tests lens does not name "Test economy". Unaffected.
   - The study `docs/research/one-instruction-per-job.md` (job 4) proposes exactly this fragment, and this change acts on it. Its preamble and index entry are not updated. **Not covered (F1).**
6. **Commit message.** It carries no trailers, and the diff loosens no test and fixes no bug, so none are required. Covered.

**Findings**

- **F1 — BLOCKING, consistency (PATTERN-research-preamble).**
  - Location: `docs/research/one-instruction-per-job.md:3-10` and `docs/research/README.md:312-313`.
  - The change acts on the study's job 4 by creating `loom-fragment-test-economy`, the name the study proposes at line 167.
  - Both the report's preamble and its index entry still say `status: open` / "Outcome: open; nothing has yet acted on the study."
  - `git diff --stat` over the range touches nothing under `docs`.
  - The rule's text, `pattern/PATTERN-research-preamble.md:22-23`: "A change that acts on a study, declines it or replaces it updates the report's preamble and its index entry in the same change".
  - Fix: set the study's status and outcome to say what job 4 landed, and update the index entry's outcome line to match.
- **F2 — MEDIUM, design.**
  - Location: `contracts/stencils/loom/loom-fragment-test-economy.md:3-4`, `contracts/stencils/stencils.go` doc comment of `LoomFragmentTestEconomy`, and `pattern/PATTERN-test-speed.md:324`.
  - All three claim every brief that writes, plans or fixes tests includes the fragment, and every rubric judging tests points at it.
  - The test-writing briefs listed under change 1 do not include it, even though each already includes its sibling fragments. The webster implementer writes each card's tests; the gatefix, landing and verify fixers fix failing tests.
  - `burler-fix-check-rubric.md` judges fix tests without pointing at the fragment.
  - Fix: include the fragment in each test-writing brief and point the fix-check rubric at it, or narrow the claim to the readers that actually reach it.
- **F3 — MEDIUM, design (one recurring gap: rule copies left behind).**
  - The operator's line in the Goal: "the rule must stand in one place that every reader links to, never duplicated".
  - These shipped texts still state parts of the rule in their own words:
    - `contracts/specs/refusal-spec.md:43-48` (broad tests, a row of its own only when it broke before or is critical, what critical means, never a blocking finding);
    - `contracts/stencils/burler/burler-fix-check-rubric.md:22-26`;
    - `contracts/stencils/harden/harden-rubric-review.md:114-118`;
    - `internal/lenses/template.yaml:67-70, 169-173, 311-318` and `internal/lenses/sets/{go,csharp,rust,python,typescript}.yaml`.
  - `pattern/PATTERN-refusal-way-forward.md:11` still points to the spec's copy.
  - The study's job 4 (`one-instruction-per-job.md:156-170`) lists `refusal-spec`, `burler-fix-check-rubric` and `harden-rubric-review` as copies of this same rule.
  - The change description defers only the lens files, and its reason, "hub config", sits uneasily with `internal/lenses/template.yaml` being a shipped template.
  - Fix: reduce each copy to its own classes and severities plus a pointer to the fragment, and send `PATTERN-refusal-way-forward` to the fragment.

Outside my lens, for the handler: `loom-plan-spec.md:30` and `loom-block-plan-format.md:15` still say a card "Carries the coverage for any new behavior it introduces". That may pull against the fragment's line "Any other case … goes untested".

Tool calls:
1. Grepped tests and docs for the changed rule wording, to find tests asserting the removed prose and docs and patterns describing it. My context had only the shipped-stencil grep.
2. Read the study preamble, its job-4 section, its index entry, and `PATTERN-research-preamble`. The first grep pointed at a study naming this fragment, which my context did not hold.
3. Read the study's index entry lines and `git diff --stat` over `docs`, to confirm the diff leaves the preamble and index untouched.

I created no throwaway repositories.
