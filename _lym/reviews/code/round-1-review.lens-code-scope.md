```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to the board entry's goal points.

**Decisions.** The answer key is the decision record alone. Its `## Goal` Idea offers one goal with two alternative routes, and the record has no `Added after Discussion` entries.
- **G1:** the row that made the edit commits it before it ends, and its gate enforces that.
- **G2 (alternative):** Finalize commits a leftover edit of the run's own agents as a fix commit and names it in the change description, instead of blocking.

**Changes mapped:**
- **C1 — `clean` gate ahead of `description` on the Describe row** (darn, hardener, jacquard and sampler recipes). Traces to G1's "enforced by its gate". It enforces undoing the edit rather than committing it; see F1.
- **C2 — Describe stencil bullets** (`contracts/stencils/landing/landing-template-describe.md:85-87`). Traces to G1 in the same undo form: change no file but the description, and put back any file lym holds the turn end over.
- **C3 — `internal/landingshed/doc.go:208-210` DescribeTable gate order.** Forced by C1: a doc C1 makes stale.
- **C4 — `TestDarnVerifyBudget` want rows, the perch test's Describe swap in `escalation_test.go:328-329`, and the tapestry fixture rows.** Forced by C1: tests and a fixture that C1 makes stale.
- **C5 — `TestRecipe_DescribeRunsTheCleanGateFirst`.** Forced by C1: the test of the traced change.
- No change traces to nothing.

**Per decision:**
- **G1:** built by C1, C2, C3, C4 and C5, with the commit replaced by an undo and only for the Describe row.
- **G2:** no change builds it. The entry offers it as an alternative ("or"), so leaving it out is no finding.

**Findings:**

1. **MEDIUM, class `decision`**, at `contracts/stencils/landing/landing-template-describe.md:85-87` and `contracts/recipes/*-recipe.yaml` (Describe row).
   - **Summary:** the amended entry asks that the row "commits it before it ends, enforced by its gate". The diff makes the Describe session undo the edit and drop it, and no `Added after Discussion` entry licenses that change of route.
   - **Evidence:** decision record `## Idea`, "The row that made the edit commits it before it ends, enforced by its gate, or Finalize commits a leftover edit … as a fix commit"; `_lym/landing/summary.md`, "The edit is undone at the row that made it, not committed by Finalize".
   - **Effect:** in the case the entry saw, a correct doc-comment fix made during Describe (`internal/gatecli/doc.go` in the gate-target-list-read-cost worktree, modified at 14:29:46 inside Describe's 14:28:51–14:29:55 span) would be thrown away rather than landed.
   - **Why the parent rules:** the writer's reason is that a commit by Describe would land unreviewed after code review. That is a sound reason, but it is the writer's own design call against the entry's literal route. Under G2, Finalize would commit the edit and name it in the change description.
   - **Fix:** leave the code in place and defer to the run's parent, who rules whether undo-at-Describe satisfies the entry or files a board note for the commit route.

2. **LOW, class `scope`**, at `contracts/recipes/darn-recipe.yaml` (agent rows without a gate).
   - **Summary:** G1 names "the row that made the edit" in general, but the diff gates only Describe.
   - **Evidence:** the darn recipe's other agent-run rows carry no `clean` gate: Bouncer at line 170, DriftVerify at lines 159 and 284, PRReview at 310 and FrictionReflect at 330. Only DarnWrite (126), BurlerFix (269) and now Describe (302) carry one.
   - **Mitigation:** the seen case's row is Describe, confirmed by the timestamps above, so the diff covers the failure that was seen. Whether the entry reaches every agent row is a reading for the handler to settle.

Tool calls:
- `grep` of the darn recipe's `engine:` and `- name: clean` lines, because my context lacked the list of which rows carry a clean gate.

No throwaway repository was created.
