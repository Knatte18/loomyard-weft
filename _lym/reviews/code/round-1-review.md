---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: contracts/specs/refusal-spec.md:43
    summary: The operator's Goal line asks that the rule stand in one place and never be duplicated, but shipped texts still restate it in their own words (refusal-spec Reaching tests, burler-fix-check-rubric, harden-rubric-review, and the shipped lens texts).
    fix: "Reduce each remaining copy to its own grounding, classes and severity, plus a pointer to the fragment. (1) contracts/specs/refusal-spec.md:43-47: drop the sentences on broad tests, a test or row of its own only when it broke before or is critical, and what critical means, and point at the test-economy rule in the shipped stencil loom/loom-fragment-test-economy.md. Keep the refusal-specific parts: the reaching test asserts the message with its way forward, and the two exempt kinds (transient raw I/O, fail-loud wiring guard). (2) contracts/stencils/burler/burler-fix-check-rubric.md:22-26: replace the two bullets with one bullet saying a fix's tests are judged by the test-economy rule, and a fix that adds, merges or drops tests as that rule allows is no finding. This rubric is read raw through its path (internal/burlerengine/prompt.go:697, rubric_path), and markers_test.go pins it marker-free, so name the fragment by a path that needs no fill, such as loom/loom-fragment-test-economy.md in the same stencils directory, never through {{.stencils_dir}}. (3) contracts/stencils/harden/harden-rubric-review.md:114-118: keep the hardener's own rule that a fault the drive found carries a regression test, and replace the rest with a pointer to the fragment. Unverified: how this rubric is read; I found no Go reader by name, so check whether its reader fills stencils_dir before you use the marker. (4) internal/lenses/template.yaml:67-71,169-173,311-318 and internal/lenses/sets/{go,csharp,rust,python,typescript}.yaml: these are embedded (internal/lenses/config.go go:embed), so they ship. Replace the restated rule with a pointer to the fragment. If the writer holds that a lens-text change must go through the config layers, defer it as a MEDIUM decision to the run's parent instead of leaving it unrecorded, since no ruling or Added after Discussion entry defers it."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/one-instruction-per-job.md:3
    summary: The change acts on the study's job 4, which proposes exactly loom-fragment-test-economy, but leaves the study's preamble and its index entry at "open; nothing has yet acted on the study", which PATTERN-research-preamble forbids.
    fix: "In docs/research/one-instruction-per-job.md's yaml preamble, keep status: open, since only one of the study's jobs is acted on, and set outcome to say that job 4, test economy, landed as the shipped fragment loom-fragment-test-economy and that the other jobs are not yet acted on. In docs/research/README.md:313, change the index entry's outcome line to the same text, opening with open. cmd/lym/researchpreamble_test.go checks that the index outcome agrees with the report's status."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: contracts/stencils/loom/loom-rubric-discussion-review.md:27
    summary: The Discussion-Write twill writer reads this rubric raw, so its test bullets now point at an unfilled {{.stencils_dir}} path, and the discussion writer's stencil does not include the fragment, so its lens review loses the rule. The change description's claim that a path reference reaches every reader does not hold here.
    fix: "Make the rule reach the Discussion-Write lens review. Either include {{template \"loom-fragment-test-economy\"}} in contracts/stencils/loom/loom-template-discussion.md, the way the plan writers include it, so the writer and the forks it spawns hold the rule, or word the two pointers at loom-rubric-discussion-review.md:27-28 and :65-66 so a raw reader can resolve them without a fill. Unverified: whether the discussion writer's seat resolves plain includes. Check that it is read through stencilstore.ReadSet or ReadForEngine before you choose the include. Then correct the sentence in _lym/landing/summary.md that says a path reference reaches every reader where an include would not."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/loom/loom-fragment-test-economy.md:3
    summary: "The fragment's header, the LoomFragmentTestEconomy doc comment and PATTERN-test-speed.md:324 all claim that every brief that writes, plans or fixes tests includes the fragment and every rubric that judges tests points at it. Neither half holds: the webster implementer, the weaver batch, the verify, landing and gatefix fixers, and the sampler agent include the sibling fragments but not this one, and burler-fix-check-rubric does not point at it."
    fix: "Include {{template \"loom-fragment-test-economy\"}} beside the existing loom-fragment-loosened-check include in the briefs that write tests: contracts/stencils/webster/webster-body-implementer.md:107 and contracts/stencils/weaver/weaver-template-batch.md:116, which already resolve plain includes. Do the same in the fixers that change tests (webster-body-verify-fix.md, weaver-body-verify-fix.md, landing-template-fixer.md, gatefix-body-darn.md, gatefix-body-guards.md, sampler-template-agent.md). Extend any include map a test of those stencils supplies, as fixStepIncludes does. The rubric half closes with F1(2). If a brief is left out on purpose, narrow the claim at all three sites to the readers that do reach the fragment."
---

### [BLOCKING] Rule copies left outside the fragment

**Location:** `contracts/specs/refusal-spec.md:43`; also `contracts/stencils/burler/burler-fix-check-rubric.md:22-26`, `contracts/stencils/harden/harden-rubric-review.md:114-118`, and `internal/lenses/template.yaml` with `internal/lenses/sets/*.yaml`.

**Issue:** The Goal quotes the operator: "the rule must stand in one place that every reader links to, never duplicated."
These texts still restate the rule in their own words:
broad tests, a test of its own only when the case broke before or guards something critical, what critical means, and merging or dropping narrow tests.
The study this change acts on lists `refusal-spec`, `burler-fix-check-rubric` and `harden-rubric-review` as copies of this same rule (`docs/research/one-instruction-per-job.md`, job 4).
It says `refusal-spec.md` "keeps its classes and points at the fragment".
The change description defers only the lens texts, calling them hub config.
They are embedded defaults that ship with lym, and no ruling defers them.

### [BLOCKING] Research study preamble and index not updated

**Location:** `docs/research/one-instruction-per-job.md:3`; also `docs/research/README.md:313`.

**Issue:** Job 4 of the study names the fragment this diff creates, `loom-fragment-test-economy`.
The study's preamble and its index entry still read "open; nothing has yet acted on the study."
`PATTERN-research-preamble` requires a change that acts on a study to update both in the same change.

### [MEDIUM] Discussion lens review loses the rule

**Location:** `contracts/stencils/loom/loom-rubric-discussion-review.md:27`

**Issue:** `internal/loomengine/twill.go:140` hands this rubric's raw path to the Discussion-Write writer, and `twill-directive.md:19` tells the writer to read it unfilled.
The rubric's two test bullets now consist only of a pointer through `{{.stencils_dir}}`.
`loom-template-discussion.md` does not include the fragment.
So the writer and its lens forks get neither the rule's content nor a path they can resolve.
The plan rubric's raw reader still gets the rule, because the plan writers include the fragment and their forks inherit it.

### [MEDIUM] Claims about the fragment's reach do not hold

**Location:** `contracts/stencils/loom/loom-fragment-test-economy.md:3`; also the `LoomFragmentTestEconomy` doc comment in `contracts/stencils/stencils.go` and `pattern/PATTERN-test-speed.md:324`.

**Issue:** All three sites state that every brief that writes, plans or fixes tests includes the fragment, and that every rubric judging tests points at it.
Neither half holds.
The webster implementer and the weaver batch write each card's tests, and the verify, landing and gatefix fixers change failing tests.
Each of them includes `loom-fragment-loosened-check` but not this fragment.
`burler-fix-check-rubric.md` judges a fix's tests with its own copy of the rule.

## Rejected

- Code-scope F2, that the diff rewrites the discussion rubric although the Goal's reader list does not name it: the rubric held a copy of the rule, so the operator's "never duplicated" line licenses the edit, as the lens itself concluded.
- Tension between the plan format's "Carries the coverage for any new behavior it introduces" (`loom-plan-spec.md:30`, `loom-block-plan-format.md:15`) and the fragment's "goes untested": no defect. The base's plan-cards block and PATTERN background already carried the same "goes untested" rule beside the plan format. Coverage may be a row or an assertion in an existing test, which the fragment allows.
- Meaning carried over: every finding kind, grounding and severity limit the plan, code and discussion rubrics, the plan-cards block, the burler fix step and the PATTERN background dropped now stands in the fragment or stays in place. That includes the constructor-only refusal test, the review-fix coverage-gap rule, never BLOCKING for a missing single-case test, and MEDIUM at most for an uncovered critical behaviour. The static-prose assertion finding is now grounded in "the rule it breaks" rather than the assertion, but the finding's location still names the assertion. That is no loss.
- Writer and reviewer in one text: the fragment's "A review raises these" list reads as information for a writer or fixer and instructs nothing a writer must not do. Every `## Test economy` pointer resolves. The darn bug passage renders through `{{.bug_entry}}` above the include. In `burler-step-fix.md` the pointer is at line 58 and the include at line 148. Each of the three stencils that include the plan-cards block also includes the fragment.
- Rendering: `ReadSet`, `ReadForEngine` and seatengine's one-level nested-include check all accept the marker-free fragment. `ReadRubric` fills the code rubric's new `{{.stencils_dir}}` as a required value at all its callers. On a hub whose deployed stencils predate the fragment, the include fails with the existing `lym stencil sync` way forward, the same path the sibling fragments take. `fixStepIncludes` and the markers row cover the test side.
