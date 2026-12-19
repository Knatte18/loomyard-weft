```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I traced who calls, reads, asserts or documents it, and checked whether the diff leaves any of them wrong.

**Per change, the set found, covered or not**

1. **CPU allowance changed from the larger of factor or baseline plus 1 to factor × baseline plus 1** (`ratchet.go` `overruns`, constant renamed from `cpuFloorSeconds` to `cpuSlackSeconds`).
   - Statements of the rule are all updated and agree with the code:
     - `ratchet.go:118` (`overruns` doc)
     - `budgetdoc.go:62-63`
     - `gateslot/config.go:59-61`
     - `gateslot/doc.go:228-229`
     - `gateslot/template.yaml:8`
     - `pattern/PATTERN-test-speed.md:367-368`
   - `gateslot/config.go:295` (guard keys) and `ratchet.go:58` don't state the formula, so nothing to update.
   - No reference to `cpuFloorSeconds` is left.
   - No stencil under `_bolt/_lym/stencils` mentions the cost baseline, and no doc under `docs/` states the CPU rule.
   - Tests: the cases in `budget_test.go` that state the figures were re-derived. Whether each case still tests what its name says belongs to the correctness lens.
2. **New field `CostOverrun.Repeated`, JSON `repeated` with omitempty** (`gateslot/budgetrecord.go:95-97`).
   - It is stored in `RunRecord.CostFindings` (`gateslot/runlog.go:167-168`).
   - Its only other code reader is `gatecli/run.go:878`, which reads just `.Package`, so it isn't affected.
   - The field is additive and omitempty, so tolerant-record readers ignore it (PATTERN-tolerant-records).
   - It is set only by `confirmed` (`ratchet.go:197-216`) and asserted by `budget_test.go:314, 327, 368`.
   - Covered.
3. **`CostFindingLine` shape: wording added between the host and the colon** (`budgetrecord.go:193-199`).
   - `BudgetFindingLines` (`budgetrecord.go:297-310`) matches only on the prefix and on `; way forward: `, so it still works.
   - The new wording therefore reaches the halt note through `loomshed/verifygate.go:389-392` and `failureLines` (`:420-428`).
   - `WithoutBudgetLines` (`:315-321`) matches on the prefix only.
   - Docs that describe the line still hold:
     - `gateslot/doc.go:265-266`
     - `budgetrecord.go:294`
     - `budgetdoc.go:73-74` (updated)
   - The fixtures `loomshed/verifygate_test.go:86-87` and `shedadapters/burlerfix_test.go:413` hold an older line shape as opaque strings. Nothing parses the part between the host and the colon, so they stay valid.
   - The `baselineraise.go:62` message refers to the line only for its package path, which is unchanged.
   - Covered.
4. **Doc statements of when a cost finding stands.**
   - `PATTERN-test-speed.md:365` and the `checkCosts` doc at `ratchet.go:222` still say a finding is past its allowance "in both runs". The diff now adds an unrepeated finding next to them.
   - Not covered: see finding 1.
5. **Declared PATTERN changes.** This round's directive declares none, so there is nothing to check.
6. **Commit message.** It has no `Pattern-Departure:` trailer. Checking the `Root-Cause:` content belongs to the handler and the scope lens.

**Findings**

1. **LOW, consistency, `pattern/PATTERN-test-speed.md:365`**
   - Summary: the bullet still says a touched package "fails the call with a cost finding for the measures past their allowance in both runs". The diff adds, three lines later in the same bullet, "A finding says whether the re-run measured each rise again". That sentence admits findings measured in one run only: a void re-run, a package the re-run left unmeasured, or a CPU rise whose re-run landed on another host with no baseline.
   - The same stale claim stands in the `checkCosts` doc at `internal/gatecli/ratchet.go:222`: "past its baseline both in the run and in rerun is a cost finding".
   - Evidence: `ratchet.go:180-187` (early returns keep the overrun as it is) and `ratchet.go:199-202` (other-host CPU rise kept, `repeated=false`). Against those, `PATTERN-test-speed.md:365-369` and `ratchet.go:222`.
   - Fix: reword both to say a finding holds the measures past their allowance in the run, cut to those the re-run measured past it again where it could measure them.

Tool calls:
1. Grep for `package_cpu_factor`, "plus a second" and "cost finding" across Go, markdown and YAML outside the manifest, to find every statement of the rule.
2. Grep for `CostFindings` and `CostOverrun{` readers, and for stencils mentioning the cost baseline, to find readers of the new field and of the line.
3. Read `run.go:870-890`, `gateslot/doc.go:255-275`, `PATTERN-test-speed.md:355-375`, and grep `docs/` for the CPU baseline rule, to check the reader and the context of the rule statements.

I created no throwaway repository.
