```yaml
lens: way-forward
outcome: reported
```

The cut cards' redundancy command, as the parent's decision spells it, reaches only tier0 tests, so the second-run proof cannot clear any tier1 deletion. The `Store.Hold` order question in card 17 is already settled by the code, but the card's proposed signature contradicts the answer.

**Findings**

1. **BLOCKING. Cards 10, 14, 19, 21 and 26, step 1 and the "run the report again" step (deletion-by-report).** `-tags integration,tmux` names no tier, so the report covers tier0 tests only.
   - **Evidence:**
     - `cmd/testtiming/main.go:13` says "The tags must name one range of tiers, such as tier0,tier1,tier2".
     - `main.go:218` says "Tags that name no tier are ignored; when no tier is left, the selection is tier0".
     - `main.go:64` gives the default as tier0,tier1,tier2.
   - **Effect:**
     - `TestCLI`, `TestTriageStart`, `TestCreelCLI` and the boardengine integration tests skip, so the report has no coverage for them.
     - The tier1 flows of cards 5 to 8 and 20 never count as covering.
     - The final step, "confirm no kept test lost its only holder", cannot pass for any tier1-held rule.
     - `TestCLI` and `TestTriageStart` in card 14, and `TestCreelCLI`'s subtests in card 21, cannot be judged by the report at all.
   - **Fix:** the command needs `-tags tier0,tier1`. The default would add tier2, which runs tmux tests from a raw go process. The run guard refuses tmux-tier go runs (`internal/shellguard/rows.go:650`, "raw module-wide, tmux-tier and llm-tier go runs are refused here").
   - **Route:** the decision record fixes the literal command, so this goes to the parent to record as a corrected command.
   - **Second effect:** even with tier1 named, `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` (tier2) stays outside the report. Card 21's step 3 then has no report proof and rests on the PATTERN lists alone; the card does not say so.

2. **MEDIUM. Cards 10, 14, 19, 21 and 26, last step ("Run the report again and confirm no kept test lost its only holder").** The step names no next action when the second report shows a rule left with no holder.
   - **Evidence:** the steps end at "confirm" in each card. `cmd/testtiming/redundancy.go:185` says "Only the removable set may be deleted together".
   - **Effect:** the commit state such a failure leaves is undefined.
   - **Fix:** name the next step. Restore the deleted test, or add the missing row to a kept table or flow, before the card's commit, then rerun the report.

3. **MEDIUM. Card 17, `checkHoldRequest`.** The card leaves an outcome question open that the code already answers, and its signature contradicts that answer.
   - **Evidence:**
     - `internal/creelengine#Store.Hold` refuses an out-of-range duration before `s.strandTarget(receiver)`.
     - For a receiver that is no strand, moving the duration check after the read swaps the duration refusal for the target error.
     - So the duration check must stay first.
     - Yet the signature `checkHoldRequest(sender, target string, duration)` takes the duration after the read.
   - **Fix:** settle it in the card. Keep the duration check in `Store.Hold`, ahead of the read, and drop `duration` from `checkHoldRequest`. Or keep a separate pure duration check called first.
   - Leaving this open is also a research-step finding under the rubric.

4. **LOW. Card 1, measure-before.** The card's only Create target is a git-ignored `.scratch/` file, so its commit holds no change.
   - The card names no step for an empty commit, such as an allowed empty commit or folding the measurement into card 2's start.
   - **Evidence:** card 1 says "the card's commit carries no file".
   - **Risk:** a dispatcher that requires a diff per card stops there.

5. **LOW. Card 27, after figures.** The card measures before its own commit, yet D8 asks for figures on the final tip.
   - D8: "the after figures on its final tip".
   - The rerun rule ("a later `measured` time or another host means another run set it, and the call runs again") is stated only on card 1. Card 27 refers to it with "as card 1 took the before figures", so this is minor.

Tool calls I made:
- I grepped `internal/shellguard/rows.go` and `cmd/testtiming/main.go`: my context had only a summary of how `-tags` is handled and whether the tmux tier is refused.
- I read `internal/creelengine/verbs.go:1235-1280` (`Store.Hold`) and grepped `redundancy.go`: my context lacked the order of `Store.Hold`'s checks and the report's rules on removable tests.
