```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the decision that asks for it, under the code-scope lens.

**Decisions (the decision record alone is the answer key):**
- G1, the goal under `## Goal`: set the budget from what a tented session sends in a normal run, or say why the overrun is expected and harmless. Changes building it: C1 and C2 build the "say why" half. The budget half is moved out of this run by A3, which the focus seed confirms is settled.
- A1, "Budget change rides on a tenter v0.13.2 fixture": A2 and A3 supersede it. What survives is its "record the measured basis in … docs/tenter-network.md", which C1 builds. A3 drops its policy-comment half, so that half is not a gap.
- A2, "Bump to the next tenter release, not v0.13.2": A3 supersedes it. A3 drops the go.mod bump, so no change is expected here.
- A3, "Budget folds into tent-policy-agent-cache; this run lands docs only": C1 builds "the tenter-network.md basis" and C2 builds "the trial report preamble". The diff carries no grants.yaml, go.mod or test edit, which A3 asks for.

**Changes:**
- C1, the new bullet at `docs/tenter-network.md:116-118`: traces to A3, and to A1's surviving docs half.
- C2, the outcome clause at `docs/research/trial-step3-rer-1b9c97-decisions.md:11`: traces to A3 ("the trial report preamble").
- C3, the index outcome at `docs/research/README.md:418-419`: forced by C2. PATTERN-research-preamble requires a change to a report's preamble to update its index entry in the same change (`pattern/PATTERN-research-preamble.md:18-19`).

**Findings:** none.
- Every change traces to a decision or is forced by one.
- Every decision still in force has a change that builds it.
- The diff makes no change outside the docs-only scope A3 sets (`_lym/discussion/decision-record.md:28`).
- Outside this lens: whether C1 to C3 call the overrun harmless, or word their claims within the evidence, is for the correctness and holistic reviews.

Tool calls: none.
