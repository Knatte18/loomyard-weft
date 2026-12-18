```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the goal points of the board entry.

**Decisions (the record has no plan and no `Added after Discussion` entries; the goal points come from `## Goal` → `## Idea`):**
- G1: when a verify call fails only on a cost baseline, halt at once instead of rerunning review and fix rounds.
- G2: the halt carries the package and its measured and allowed counts.
- G3: the halt names `lym gate baseline raise` as the parent's way forward.
- G4: every halt's way forward names the verb that serves the run's recipe.

**Changes → decisions**
- C1, `burlerfix.go:451-482`: `fixedExit` sends a terminal gate (`Gate.Reason != ""`) to a Halt Stuck and keeps the round. Traces to **G1**.
- C2, `burlerfix.go:485-490`: `terminalGateStop` cuts the reason to its first paragraph. Traces to **G2/G3**, since it carries the verify stop's text.
- C3, `burlerfix.go:33, 259, 441, 447-448` and `doc.go:153-155`: comment and doc updates. Forced by C1.
- C4, `burlerfix_test.go`: the terminal row replaces the "a failed gate" row, and the spans assertion moves into it. Forced by C1.
- The diff has no change without a trace.

**Decisions → changes**
- G1: C1, partly. The skip path in `burlerengine.Fix`/`checkGates` (fix.go:246-261) ignores `Terminal` and still spawns a fixer over a terminal verify stop.
- G2: none in effect. C2 passes on `BudgetStop()`, which holds only package import paths. `verifytree.BudgetFindings` comes from `gateslot.FindBudgetFindings` (budgetrecord.go:201-215), which reads only the package list. The counts appear only in the test's made-up `budgetStop` string.
- G3: C1+C2. `BudgetAdvice()` (verify.go:179) holds the raise command.
- G4: none. `wayForward()` (burlerfix.go:160-162) still names `lym loom goto`. The summary leaves this to a follow-up, and the record holds no decision that defers it.

**Findings**

1. **BLOCKING · scope** · `internal/shedadapters/burlerfix.go:480`. The halt reason does not carry the package's measured and allowed counts that the Idea asks for.
   - Evidence: `verifytree/verify.go:172` `BudgetStop()` appends only `r.BudgetFindings`. `gateslot/budgetrecord.go:201-215` says the budget line "names the packages' import paths joined by \", \"", with no counts. The counts sit in the `gate test: budget finding:` lines of the log (budgetrecord.go:117), and `terminalGateStop` drops them together with the `Full log:` paragraph (`loomshed/verifygate.go:365`).
   - Test: `burlerfix_test.go` `budgetStop` makes up "2845 git calls over its cost baseline of 2194", which the real `verifyFailureFindings` never produces.

2. **BLOCKING · scope** · `internal/shedadapters/burlerfix.go:160-162`. Goal point G4 is not built. `wayForward()` still renders `lym loom goto --to &lt;row&gt;`, which a batten run refuses (the board entry's "Seen" paragraph).
   - Three refusals still use it: line 292 ("round N has no accepted review", the very halt the board entry quotes), line 308 and line 433.
   - `_lym/landing/summary.md` "Design decisions" item 4 leaves this to a follow-up, but `## Decisions` and the Added-after-Discussion entries hold no deferral.

3. **MEDIUM · scope** · `internal/burlerengine/fix.go:150-160` together with `checkGates` (fix.go:246-261). The "halt at once" goal is only partly built.
   - When a review holds no fixer work, `checkGates` turns a terminal verify result into gate findings and spawns a fixer with "No rerun or fixer mends it" as its work.
   - The halt comes only after that fixer's own gate fails again. A fix session therefore still runs on a stop the Idea says to halt on at once.

Tool calls: none. The inherited context held everything the trace needed.
