```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to the goal point of the board entry that asks for it.

**Decisions.** The answer key is the decision record alone. Its `## Goal` is the board entry, whose "What to do" offers three options under "Pick one or more". The record holds no `Added after Discussion` entries.
- **G1:** let a run agent run the whole tmux tier on the farm when a recorded decision asks for it, if the memory and stray-process reasons do not hold there.
- **G2:** make `lym loom decision add` and the review instructions state that a run agent cannot run a whole tmux tier, so that no decision or finding asks for one.
- **G3:** make the refusal name the way to get a whole-tier run, such as asking the parent.

**Changes, each mapped to a decision:**
- **C1:** the refusal string in `internal/gatecli/run.go:405` now adds "on this machine or the farm" and a way to a whole run through the parent and the operator. → G3. Forced by C1, with no separate trace needed:
  - the `tmuxTierRefusal` doc comment (`run.go:393-395`);
  - the `gatecli` package doc (`doc.go:156-157`);
  - `TestTmuxTierRefusal`'s `wantRefusal` constant and doc comment, plus the new row `all_scope_of_the_tier_on_the_farm` (`cli_test.go:28-58`). The row pins that the farm stays refused, which is the outcome of declining G1. The `beamsetting` import is forced by that row.
- **C2:** the new passage in `contracts/orchrole/orch-role.md:166-168` tells the parent never to record a call, or rule a finding in scope, that asks for a whole tier run. → G2. The parent is the one who records decisions with `decision add` and rules findings in scope, so this carries G2's "no decision or finding asks for it" to the session that writes them.
- **C3:** the new paragraph in the help of `lym loom decision add` (`internal/loomcli/decision.go:2262-2266`) → G2, which names this verb directly.
- **C4:** the new "Do not flag" bullet in `contracts/stencils/loom/loom-rubric-code-review.md:58-60` → G2, the "review instructions" half.

**Decisions, each mapped to its changes:**
- **G1:** no change builds it. G1 is one option of "pick one or more", and the change description declines it with a reason: `placeRun` falls back to this machine. So the missing G1 is no scope finding.
- **G2:** C2, C3 and C4.
- **G3:** C1.

**Findings:** none. Every hunk traces to G2 or G3, or is forced by C1. The board entry's "pick one or more" is met by G2 and G3, and no change goes beyond what the entry licenses.

Tool calls: none. My inherited context already held the decision record, the diff pieces, the commit log and the change description.
