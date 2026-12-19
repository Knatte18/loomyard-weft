```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes on concrete inputs.

**Cases run**

- **`ratchetPolicy.overruns` CPU branch** (`internal/gatecli/ratchet.go:138-143`): correct in every case.
  - Base 4, factor 1.5, got 7: allowed 7, and 7 &gt; 7 is false, so there is no rise. Got 7.0001 is a rise.
  - Base 0, got 1.1: allowed 1, so it is a rise, the same result as the old `max(0, 1)`.
  - Factor 1, base 3: allowed 4, the same as the old `max(3, 4)`.
  - Factor 2, base 0.5: allowed 2 where the old rule gave 1.5. That is looser, which is the intent.
  - Factor 0: the check is skipped.
  - No baseline for the host: the check is skipped.
- **`execution.confirmed`** (`internal/gatecli/ratchet.go:180-218`):
  - `rerun == nil`: `Repeated` stays false. Correct, and unreachable for a touched package anyway, because `checkBudget` re-runs every touched package (`internal/gatecli/budget.go:246-262`).
  - Void re-run: false, and the line says the re-run could not measure. Correct.
  - Re-run failed, unmeasured or uncosted (early return at line 185): false. Correct.
  - Same host, every rise repeated: true. Correct.
  - Some rise not repeated (`index &lt; 0`): that rise is dropped and `repeated` stays true over the rises that remain. If every rise drops, `Rises` is empty and no finding is made. Correct.
  - Re-run on another host with no CPU baseline, a count rise and a CPU rise: the CPU rise stands and `repeated` is false. Correct; the test at `internal/gatecli/budget_test.go:362` pins it.
  - Re-run on another host that holds its own CPU baseline, rise repeated there: `repeated` is true and `secondRises` is judged against that host's allowance. Correct, though the wording is ambiguous (finding 1).
  - CPU rise repeated on a loaded host: it moves to `loaded`, `repeated` stays true, and only repeated count rises remain in the finding. Correct.
- **`gateslot.CostFindingLine`** (`internal/gateslot/budgetrecord.go:193-200`), both values of `Repeated`: the inserted clause holds no `;` and no `; way forward: `. So `BudgetFindingLines` (`internal/gateslot/budgetrecord.go:304`) still cuts the line correctly, and the halt note (`internal/loomshed/verifygate.go:389-390`) carries the new clause. `WithoutBudgetLines` matches on the prefix only, so it is unaffected. Correct.
- **`CostOverrun.Repeated`** JSON `omitempty`: false is left out of the record, and readers tolerate the new key. Correct.

**Findings**

1. **LOW, consistency.** At `internal/gateslot/budgetrecord.go:196`, the repeated wording reads as if the re-run ran on the first run's host. When the re-run lands on another host that holds its own baseline, the line reads "rose past its cost baseline on neve in its run and again in its re-run". It names only `overrun.Host`, while the CPU figure shown is `min` of two hosts' samples against neve's allowance. Evidence: `internal/gatecli/ratchet.go:199` and `:208`, and `internal/gateslot/budgetrecord.go:198`.

**Outside this lens**

- `internal/gatecli/ratchet.go:208` is not changed by the diff but has a defect. Take a re-run on another host whose own lower baseline it exceeds: neve allowance 7 against a first sample of 8, then 5 on septim against a septim allowance of 4. The finding then shows a measured value of 5 against neve's allowed 7, a negative margin.
- In `internal/gatecli/budget_test.go:337`, the case named "the same CPU time on a machine whose own baseline allows it passes" uses 7. That value now passes on neve too, so the case no longer shows that the host matters.

Tool calls: none. Everything needed was already in context.
