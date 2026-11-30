```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: I traced each change in the diff to the amended board entry's goal points and its `Added after Discussion` entry.

**Decisions**
- **D-G1 (Part 1):** make the two stencils agree. The chosen option is the review format's rule that a `fix` never asks the fixer to send a message, plus how a finding that needs a parent record is classed and routed.
- **D-G2 (Part 2, "What to do" first sentence):** add a fix-step rule. After the fixer adds or changes a test's assertions, it breaks the covered code, runs that one test through `lym gate test`, confirms it fails, and restores the code.
- **D-G2b (Part 2, "Consider"):** a reviewer whose `fix` moves or weakens an assertion names as unverified that the test still fails. This one is optional.
- **D-A1 (Added after Discussion, "No test seam"):** add no test, change only the prompt wording in `burler-review-format.md` and `burler-step-fix.md`, and change no Go code.

**Per change**
- **C1:** `contracts/stencils/burler/burler-review-format.md:46-50`, the no-message rule. It raises a parent-record need as a `decision` finding whose `fix` names the record, and puts a target change the same defect needs into a separate finding. Traces to D-G1: "classed" is `decision`, and "routed" is "so the finding reaches the parent".
- **C2:** `burler-review-format.md:45`. A `fix` that moves, widens or drops an assertion names the still-fails fact as unverified. Traces to D-G2b.
- **C3:** `burler-step-fix.md:54-55`. The fixer defers the part of a `fix` key that asks for a message or a record, and makes the rest of the change. Traces to D-G1 as the fixer-side half of making the stencils agree, so the fixer's text matches the review format's no-message rule. It is not unrequested scope.
- **C4:** `burler-step-fix.md:57-70`, the red-check rule (break, run one test, confirm the failure, restore and check with `git diff`), with two additions:
  - the fixer names each test it checked in the fixer-report;
  - with no gate, it names the test as not red-checked.

  The rule traces to D-G2, and both additions are forced details of how its result is reported.
- **C5:** `burler-step-fix.md:2`, the leading comment, now names the red-check. A doc edit forced by C4.

**Per decision**
- D-G1 is built by C1 and C3.
- D-G2 is built by C4, with C5 forced by it.
- D-G2b is built by C2.
- D-A1 holds: the range has one commit, it touches only the two named stencils, and it adds no Go file and no test.

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point has a change that builds it. I raise no scope finding on whether the routing claim in C1 holds in the Code-Review segment (`scope_closed`, decision escalation through the Bouncer). That is a correctness question and belongs to another lens or the handler.

Tool calls: none. My inherited context already held the diff, the decision record, the commit message and the stencils.
