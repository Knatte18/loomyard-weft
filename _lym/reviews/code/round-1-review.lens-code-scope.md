```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the goal points and the added entry of `_lym/discussion/decision-record.md`.

**Per change**

- **C1** (`contracts/stencils/loom/loom-rubric-code-review.md:107-108`): two sentences added to "The change description" bullet. A `fix` key that edits the description must follow the final-summary spec, and the rubric names the validator and the formats of the Door and Blast radius lines. It traces to G1, and also to G3 because it states the one-word rule for Blast radius.
- **C2** (`contracts/stencils/loom/loom-rubric-code-review.md:117-118`): the blast-radius sentence of the Merge danger bullet now says its `fix` key proposes one word. It traces to G3.
- **C3** (`contracts/stencils/burler/burler-step-fix.md:55-57`): the new "Change description rule" heading and its first sentence. A fixer that edits `_lym/landing/summary.md` runs `lym loom validate-description` after its last edit and fixes every finding before it ends its turn. It traces to G2 and G4.
- **C4** (`contracts/stencils/burler/burler-step-fix.md:58`): a `fix` key that proposes text the validator refuses is fixed differently. It traces to G2 and to the #308 complaint that "a fixer has no instruction that would stop it from applying it". The validator run that G2 requires can only pass if the fixer does not apply that text.
- **C5** (`contracts/stencils/burler/burler-step-fix.md:2-3`): the header comment's list of the file's contents gains "validate an edited change description". It is forced by C3, because the banner lists the file's sections.

**Per decision**

- **G1** (#300, first point: the rubric requires a fix on the change description to conform to the final-summary spec): C1.
- **G2** (#300, second point: the fix step has a fixer that edits the description run `lym loom validate-description` before ending its turn): C3, C4.
- **G3** (#308, first option: state the one-word Blast radius rule in the "names less than the diff can break" bullet): C2, and C1 too.
- **G4** (#308, second option: the fix instructions require `lym loom validate-description` after any edit to the summary): C3.
- **A1** (Added after Discussion, "No test seam": only the two stencils change, no Go behaviour, no red-first test): the diff touches only those two files and adds no test (`git diff --stat` over the range). It holds.

**Findings:** none. Every change traces to a decision or is forced by a traced change, and every decision is built by at least one change.

Tool calls: none.
