---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    location: internal/gatecli/budget_test.go:337
    summary: the case "the same CPU time on a machine whose own baseline allows it passes" measures 7 CPU seconds, which the new allowance (4 x 1.5 + 1 = 7) also lets pass on neve, so the case no longer shows that the run's own host baseline decides
    fix: "In internal/gatecli/budget_test.go, change the row at line 337 to measure 8 CPU seconds: first costed(pkgA, 30, 8) and wantPackageCosts costOf(30, 8). The row at line 324 fails that 8 on neve, where 4 x 1.5 + 1 allows 7, and septim's baseline of 6 allows 10. Unverified: that the row then fails when the host lookup in ratchetPolicy.overruns is broken to use neve's baseline."
    origin: handler
  - id: F2
    severity: LOW
    class: consistency
    location: internal/gateslot/budgetrecord.go:196
    summary: the repeated wording reads "rose past its cost baseline on neve in its run and again in its re-run" even when the re-run ran on another host judged against that host's own baseline, so the line implies the re-run ran on the named host
    fix: "In CostFindingLine, word the repeated case so that it doesn't tie the re-run to overrun.Host. For example: \"in its run and again in its re-run\" becomes \"in its run, and its re-run measured it past its allowance again\". Keep the substring \"; way forward: \" out of the inserted text, so BudgetFindingLines still cuts the line."
    origin: lens:code-correctness
  - id: F3
    severity: LOW
    class: consistency
    location: pattern/PATTERN-test-speed.md:365
    summary: "the bullet the diff edits still says a cost finding is for the measures past their allowance in both runs, while its new sentence says a finding tells whether the re-run measured each rise again; the checkCosts doc at internal/gatecli/ratchet.go:222 makes the same both-runs claim. A void re-run, an unmeasured re-run or another host with no CPU baseline leaves a one-run finding."
    fix: "Reword pattern/PATTERN-test-speed.md:365 to say the call fails with a cost finding for the measures past their allowance in its run, cut to those the re-run measured past it again where the re-run could measure them. Reword the checkCosts doc comment at internal/gatecli/ratchet.go:222 to the same rule."
    origin: lens:code-affected-set
  - id: F4
    severity: LOW
    class: scope
    location: internal/gateslot/budgetrecord.go:193
    summary: "the board entry asks the halt note to say which remedy applies, so the operator can tell a real rise from noise. The finding line now says whether the re-run repeated the rise, but not that the CPU allowance it quotes already holds a second of noise slack: RisesText folds the slack into the allows figure unnamed."
    fix: "In CostFindingLine, or in RisesText for a rise whose Measure is CPU seconds, state that the allowance includes the second of slack for noise. For example, append \"(its factor plus a second of slack)\" after the CPU rise's allows clause. Keep the substring \"; way forward: \" out of the text, so BudgetFindingLines still cuts the line."
    origin: lens:code-scope
  - id: F5
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:21
    summary: "the design-decisions bullet says the overshoots the issue reports passed both samples by 0.1 to 0.4 s, but the issue's battencli overshoot is 2.9 s (46.8 past 43.8), as the summary's own later bullet concedes"
    fix: "In _lym/landing/summary.md, reword the bullet to say that four of the five overshoots were 0.1 to 0.4 s and that the fifth, battencli's 2.9 s, still fails under the slack. Drop the claim that the slack is all that was missing."
    origin: handler
  - id: F6
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:29
    summary: "the blast radius names gatecli, but the diff also changes gateslot's CostOverrun record field and its CostFindingLine text. The halt notes in loomshed's verifygate quote that text through BudgetFindingLines, so a wrong change breaks more than gatecli."
    fix: "In _lym/landing/summary.md, change the line to \"**Blast radius:** gate\", one word covering both gatecli and gateslot."
    origin: handler
---

### [MEDIUM] Host-baseline test row no longer shows that the host decides

**Location:** `internal/gatecli/budget_test.go:337`

**Issue:** The row named "the same CPU time on a machine whose own baseline allows it passes" refers back to a CPU time that fails on neve.
Before this change, 7 CPU seconds failed on neve, where `max(6, 5)` allowed 6.
Under `base*cpuFactor + cpuSlackSeconds`, neve allows 7, and `7 > 7` is false, so 7 passes on neve as well.
The row passes whichever host's baseline the code reads, so it no longer pins what its name states.
The neighbouring failing row moved to 8, and this row was left at 7.

### [LOW] Repeated wording ties the re-run to the first run's host

**Location:** `internal/gateslot/budgetrecord.go:196`

**Issue:** `confirmed` judges a re-run on another host against that host's own CPU baseline (`internal/gatecli/ratchet.go:189`, `:195`), and it can mark that finding `Repeated`.
The line then reads `... on neve in its run and again in its re-run`, which says the re-run ran on neve.

### [LOW] Rule text still says a cost finding is past in both runs

**Location:** `pattern/PATTERN-test-speed.md:365`

**Issue:** The bullet the diff edits now says a finding says whether the re-run measured each rise again.
The same bullet still opens with a cost finding for the measures past their allowance in both runs.
The `checkCosts` doc comment at `internal/gatecli/ratchet.go:222` makes the same both-runs claim.
`confirmed`'s early returns (`ratchet.go:181-187`) and its other-host CPU branch (`ratchet.go:199-202`) keep findings that only the first run measured.
The diff makes those findings visible through `Repeated: false`.

### [LOW] Finding line does not name the CPU slack

**Location:** `internal/gateslot/budgetrecord.go:193`

**Issue:** The goal's third point asks the halt note to say which of the two remedies applies.
The line now tells a repeated rise from a single sample.
The quoted allowance, such as `past the 44.8 a baseline of 29.2 allows`, holds the second of noise slack without saying so.
So an operator cannot see that noise was already allowed for.

### [LOW] Change description understates the issue's overshoots

**Location:** `_lym/landing/summary.md:21`

**Issue:** The bullet claims the overshoots passed both samples by 0.1 to 0.4 s.
The issue lists battencli at 2.9 s past its allowance.
The bullet's conclusion, that the missing piece is the slack, rests on that range.

### [LOW] Blast radius narrower than the diff

**Location:** `_lym/landing/summary.md:29`

**Issue:** `**Blast radius:** gatecli` leaves out gateslot.
The diff changes gateslot's run-record type, `CostOverrun.Repeated`, and its finding-line text, `CostFindingLine`.
Those reach the stop notes that `internal/loomshed/verifygate.go:389` builds.

## Rejected

- Door `two-way`: the `repeated` key is additive with `omitempty`, and readers of records tolerate unknown keys under PATTERN-tolerant-records. `gate.package_cpu_factor` keeps its meaning as a factor, and no `hubreconcile` reinterpretation is involved, so a revert undoes the effect.
- The correctness lens noted that a re-run on another host shows `min` of two hosts' samples against the first host's allowance (`ratchet.go:208`). That code is not changed by this diff, so it falls outside the review range.
- `Root-Cause:` and the summary say no slack was left once a baseline passed two seconds. That holds for the default factor of 1.5, which the summary's figures use. It names the defect the diff removes: the larger of the two in place of their sum.
- No test asserts `CostFindingLine`'s text for either `Repeated` value. The line's added clause is wording a person reads in a stop note. Its parse by `BudgetFindingLines` depends only on the prefix and `; way forward: `, which the diff leaves unchanged. The `Repeated` field itself is asserted both true and false in `budget_test.go`.
- No row covers the exact slack boundary (7.0 on neve). The 6.1 row and the 8 row cover both sides of the rule. A row at the boundary would add a corner with no history of breaking.
