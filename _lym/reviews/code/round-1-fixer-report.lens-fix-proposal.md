```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that were applied as proposed (F1–F4, F7–F9, plus the F5 and F8 test changes).

**Findings**

1. **MEDIUM** — `contracts/orchrole/role-autonomy.md:132-135` (F3, the added "At `halts`" sentence).
   - The proposal splits behaviour into `full` and `halts` only, but the knock-off row is also `none` at `off`: `ActionKnockOff` has `off: VerdictNone, halts: VerdictNone, full: VerdictLym` (`internal/stopclass/actions.go:277-279`).
   - An orch rendered at `off` reads a column without that row and finds no rule for a halt it has no settling action for. The paragraph's old "never relay… leave it open" wording is gone, so nothing there says nobody posts it at `off` either.
   - The reviewer's fix wrongly claimed the row is `lym` at `full` and `none` at `halts` only.
   - Suggested change: say "At `off` or `halts`, nobody posts it".
   - There is also a mild tension with `role-autonomy.md:14`, "lym takes every step it leaves out, or nobody does, and you do nothing on them". The new line has the orch relay a halt whose lym post is left out. The sentence should say that the relay is the orch's own class-6 knock-off, not the left-out step.

2. **LOW** — `contracts/orchrole/orch-role.md:203` (F4, the new preamble).
   - "Every review escalation below, and a design call" is ambiguous for the two Bouncer bullets, "An exhausted bounce budget at a producer" and "A converged Bouncer…".
   - Both are review-round stops, so they can be read as covered by the preamble, which says to record the call first with `lym loom decision add`. The base text recorded no decision for them.
   - The fixer restored each bullet's own `lym loom resume`, so the resume step is now stated twice.
   - Naming the covered bullets (hand-on, `decision`, `stalemate`, out of rounds, design call) would remove the ambiguity.

F1, F2, F5, F7, F8 and F9: no case found where the proposed change is wrong.

**Calls**
1. `sed -n 255,300p internal/stopclass/actions.go; grep -n "left out\|nobody" contracts/orchrole/role-autonomy.md`. I needed the knock-off row's per-level verdicts and the file's intro wording, and my context lacked both.

No throwaway repositories created.
