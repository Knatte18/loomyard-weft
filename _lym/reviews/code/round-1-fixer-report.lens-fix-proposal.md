```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that were applied as proposed (F1–F7).

**MEDIUM: the F4 sentence in `loom-run-calls-spec.md`, "## The arbiter at a review escalation", conflicts with the arbiter template.**

The added sentence says that where a rule above "names a step only the run's parent takes, such as asking the operator, `lym loom decision replace` or `lym board upsert --record-file`, the arbiter hands on instead." Two concrete cases break it:

- **Correcting an earlier decision.** The stop asks to correct a false clause in the decision record on a run past its approval.
  - The spec's recording section sends "a change or withdrawal of an earlier decision on a run past its approval" to `lym loom decision replace`, so the new sentence tells the arbiter to hand on.
  - `loom-template-arbiter.md` says of exactly this case: "record that edit as a decision that names the clause and its exact replacement. That is the one decision edit you make".
- **The tmux-tier rule.** The rule offers the parent two steps: ask the operator, or name the package's or one test's run.
  - The new sentence picks out "asking the operator" as grounds to hand on.
  - The template says to hand on only when the board entry or decision record itself asks for a whole run, and otherwise to name the narrower run.

A fix is to let the arbiter's prompt win where it gives its own way for a step, and hand on only where it gives none. For example: "Where a rule there names a step only the run's parent takes and your prompt gives no way of your own, hand on."

The other proposals (F1, F2, F3, F5, F6, F7) produced no finding.

Tool calls:
- One `cat`/`sed` read of the `bouncer-fragment-decide-*` fragments and `parentSeat` construction in `internal/loomcli/parentseatwiring.go`, to test F3 and F5 against what the brief and the ask lines name; my context held neither.

No throwaway repositories were created.
