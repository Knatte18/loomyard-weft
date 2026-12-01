```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the reviewer proposals the fixer carried out (F1, F3, F4, F7–F15; F2 was an own change).

**Findings**

1. **MEDIUM**, `_lym/landing/summary.md`, To check by hand, first bullet (F13, fixed as proposed). The text says "An unknown profile in `gate.risk` fails every verb on the full wiring". That is false.
   - `withRiskBudget` ranks the change first and returns when `gate.RiskProfile(level) == ""`. It looks up `profiles.ByName[name]` only for the level the change has.
   - A bad `high_profile` therefore blocks nothing on an empty, unranked or low-risk change, on a standalone run, or when the change cannot be read.
   - F13's proposed wording fixed which verbs are named and kept the false "every". The Design decisions sentence "An unknown profile name fails the wiring" has the same gap.

2. **MEDIUM**, `landingdeps.go#codeBudgetZero` (F1), together with the `loomcli/doc.go` line "A `lym loom run` process keeps the budget it wired at its start" (F15). The two proposals disagree inside one `lym loom run` process.
   - The engine's Code-Review budget is fixed at wire time, while `codeBudgetZero` now ranks HEAD at call time.
   - Case: layered soft cap above 0, `low_profile: speed`, `high_profile: wide`. A resume wires over a Markdown-only change, so the engine's budget is 0 and no review round runs. Parent-Align's merge fixer then commits a `core/` file.
   - The seam now ranks the change high and reads the review as on. `judgeFixerChange` (`internal/landingshed/parentalign.go:442`) returns nil without applying the caps, and this process runs no Code-Review. The fixer's change is neither reviewed nor capped.
   - The mirror case halts over-cap although the engine would have reviewed the change.
   - The doc says the full wiring and the off check both "read that budget", but they can read different ones. Under the stepped driver the next step re-wires, so the gap is specific to `lym loom run`.

3. **LOW**, `loomengine.ApplyCodeBudget` (F10, fixed as proposed). The proposal refuses only negative and non-integer values, so part of the premise stands: the overlay still skips the `reviewbudget` check's other rule, hard cap not below soft cap.
   - A profile block of `{max_bounces: 5}` over a layered hard cap of 3, or `{hard_max_bounces: 1}` over a soft cap of 2, is applied silently.
   - `reviewbudget.CheckResolved` refuses that state when it comes from `loom.yaml`.
   - The existing row "the hard cap alone keeps the layered soft cap" asserts such a state (soft 2, hard 1).

4. **LOW**, F12 (fixed as proposed). The proposal added the decode row and the standalone step only. The finding's summary also named the `highRiskChange` degrade paths (no parent branch, unreadable diff), which still have no test. The fixer-report should say so rather than count the whole finding as covered.

No case built against F3, F4, F7, F8, F9, F11 or F14.

**Tool calls**
- One `grep` of `judgeFixerChange` and the `CodeReviewOff` uses in `internal/landingshed`: my context had only the review's description of that gate, and finding 2 depends on which way it goes.

No throwaway repositories created.
