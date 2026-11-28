```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer applied as written (fix-proposal lens).

**BLOCKING: `_lym/landing/summary.md`, `## Merge danger`, the new `**Blast radius:**` line (F4's proposal)**

The proposal replaces a valid one-word value with a multi-word list, so the summary now fails its own validator.

Evidence:
- `contracts/specs/loom-final-summary-spec.md:42`: "**Blast radius** is one word naming what breaks if the change is wrong, such as a module, a role or `board`."
- `contracts/specs/loom-final-summary-spec.md:48` lists "a blast radius other than one word" among the failures.
- `internal/summaryparser/description.go`, `mergeDangerFindings`: `case radius == "" || len(strings.Fields(radius)) != 1` yields `merge-danger-blast-radius: ... want one word`.
- The old value `pairteardown` passed this check.

The review's premise, that the radius names less than the diff can break (`loom-rubric-code-review.md:115`), can still be met with a single broader word covering both the board writes and the hand-over pushes, such as `pushes`. The two-way door line is unaffected. So F4 should be `fixed-differently`, with the proposed module and caller list not used. If the detail is worth keeping, it belongs in the summary's body, which `## Changes` already largely covers.

F1, F2 and F3: I built no case where the proposal is wrong.

Tool calls:
1. Grep for "Blast radius": my context had no format rule for that line.
2. Read `internal/summaryparser/description.go` and grep the contracts: my context had neither the validator nor the spec lines.
