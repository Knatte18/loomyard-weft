```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each thing the diff changes, I listed everything that calls, reads, asserts or describes it, and whether the diff leaves that member right.

**Per change, the set found:**

1. **`fixedExit` terminal branch (Halt pointer, kept round, no `HaltKind`, no `StuckCause`).**
   - `shedengine/run.go:416-434`: Halt blocks at the row and is budget-exempt. Covered.
   - `loomshed/formatstep.go:46-56`: no format on a Halt, since `BudgetExempt` is false; formatting runs on the resume hand-on. Covered.
   - `highestCompleteRound`/`roundComplete` resume hand-on. Covered when the fixer report exists.
   - `sheddriver/landingrerun.go:18-31` and the driver's `HaltKind` reading (`shedengine/doc.go:70-73`). Not covered: the halt sets no kind (F2).
   - `contracts/recipes/darn-recipe.yaml:269-273`, the Code-Burler-Fix verify gate comment. Not covered (F3).
   - `sampler-recipe.yaml` and `arras-recipe.yaml` BurlerFix rows share the producer. Covered.
   - `internal/shedadapters/doc.go:153-155`. Updated.
2. **Halt reason text** (`terminalGateStop` over `GateOutcome.Reason`).
   - Producers: `loomshed/verifygate.go:240`, through `verifyFailureFindings` at `:346-360`, is the only Terminal producer on a fix row's gates (`clean`, `verify`).
   - The reason reuses the verify gate's text at a site whose resume behaves differently. Not covered (F1).
   - `PATTERN-refusal-way-forward` (`PATTERN.md:30`). Not covered (F1).
3. **Test row `a terminal gate halts with its stop and keeps the round`.** Its fixture does not match the real producer's output (F4).
4. **`gateFailedReason` (`gateattempts.go:33`)** keeps its terminal branch for the other callers (`multillm.go:212`, `:328`). Unchanged and still consistent.
5. **Commit message.** The `Root-Cause:` trailer names `fixedExit`'s defect, which the diff touches. There is no `Pattern-Departure:` and no `Loosened-Check:` trailer, and none is needed. Covered.
6. **Declared PATTERN changes.** None are declared. Nothing to check.

**Findings:**

- **F1 — MEDIUM, consistency.** `internal/shedadapters/burlerfix.go:480`. The halt reason pastes the verify gate's first paragraph unchanged, and at this row that paragraph contradicts the halt's own closing clause.
  - For an unjudged stop it says "resuming it runs the gate again". A resume of the fix row instead hands the kept round to the Bouncer with no gate run (`loomshed/verifygate.go:350`; `burlerfix.go:275-281`).
  - For a budget stop it says "send the run back to cut each named package's tests", and it ends "each package's budget finding line in the output names what rose". The output's log path sits in the second paragraph, which `terminalGateStop` drops (`verifygate.go:352`, `:360`).
  - Both readings leave the way forward wrong or unreachable from the halt, against `PATTERN-refusal-way-forward`.
- **F2 — LOW, consistency.** `internal/shedadapters/burlerfix.go:479`. The terminal Halt sets no `OutputPointer.HaltKind`.
  - Drivers tell a halt's cause by its kind, never by its reason text (`shedengine/doc.go:70-73`).
  - The same verify stops at Finalize carry the kinds `budget-only`, `memory-pressure` and `runner-crash`, which the driver reads to decide a rerun (`landingshed/handback.go:35-43`, `:87`; `sheddriver/landingrerun.go:23`).
  - The fix row's halt is therefore unclassifiable by any reader of the status.
- **F3 — LOW, consistency.** `contracts/recipes/darn-recipe.yaml:269-273`, with the matching rows in `sampler-recipe.yaml` and `arras-recipe.yaml`.
  - The comment on Code-Burler-Fix's verify gate still says it "re-prompts the fix session with the findings until it passes".
  - A terminal stop now halts the run at this row and keeps the round, and the comment does not say so.
  - The Darn-Write gate comment does describe its own terminal stop (`darn-recipe.yaml:153`).
- **F4 — LOW, consistency.** `internal/shedadapters/burlerfix_test.go:399-401`. The fixture `budgetStop` is not what the real producer emits.
  - It carries "2845 git calls over its cost baseline of 2194", and its way forward is the baseline-raise alone.
  - The real first paragraph names import paths only, with no counts: `BudgetStop` and `FindBudgetFindings` (`verifytree/verify.go:171-173`; `gateslot/budgetrecord.go:201-215`). Its way forward opens with "send the run back to cut each named package's tests" (`verify.go:177`).
  - So the test certifies a reason shape that production never produces.

No throwaway repositories were created.

Tool calls:
1. grep of docs, stencils, contracts and pattern for wording on the fix-row gate's failure path: the manifest held no docs beyond `shedadapters/doc.go`.
2. grep of the hits from call 1 for terminal and cost-baseline wording: to tell which of them describe this path.
3. grep for "baseline raise" and "cost baseline" in contracts, pattern and orch stencils, plus the halt lines of `shedadapters/doc.go`: the rule documents for the stop.
4. Read of `PATTERN-test-speed.md:355-375` and a grep for `HaltKind` consumers outside shedengine: the readers of the halt's kind were not in the manifest.
5. Read of `sheddriver/landingrerun.go:15-40` and a grep for `TransientLandingHalt` and `HaltBudgetOnly`: how drivers act on the same stop's kind.
