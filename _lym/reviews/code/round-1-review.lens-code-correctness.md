```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the ruling-at-Describe diff.

**List: function or branch, case run, result**

`loomcore.JudgeRulingRow`
- `("Code-Bouncer", "Describe", false)`: `Notify` true, no refusal. Correct.
- `("PR-Review", "Describe", true)`: same result, so the flag changes nothing there. Correct.
- `("", "Describe", false)`, no status file with a review already run: differs from Describe, so the ruling is taken and notified as before the diff. Correct.
- `("Describe", "Describe", true)`: zero value, taken silently. Correct.
- `("Describe", "Describe", false)`: the refusal names the row and the way forward, and `Notify` is false as the type's doc states. Correct.

`decisionRuleVerb`
- **Failing `readStatus` or `scopeClosed`:** each returns its refusal before `JudgeRulingRow` runs, so nothing is judged on a zero status. Correct.
- **Open scope, such as a hardener run at Describe or any run at Finalize:** the existing open-scope refusal comes first. The new branch is not reached and nothing is written. Correct for the code's order.
- **Describe without the flag:** it refuses before the ruling is built, written or committed, and the deferred lock release runs. Passing the text through `refuse("%s", row.Refusal)` is safe for any `%` in it. Correct.
- **Describe with the flag, state running, paused or halted:** the row check reads `CurrentProducer` only, so the state does not matter. The ruling is written and committed, and `notifyLiveRuns` is not called. Correct.
- **Describe with the flag and a 10,000-character call:** `row.Notify &&` short-circuits `noticeFits`, and the ruling is recorded. No notice needs to fit, so this is correct.
- **Other row with a 10,000-character call:** `noticeFits` is false and the verb refuses before the write, as before. Correct.
- **Describe with the flag, commit fails:** `errRulingCommit` gives the fabric-commit way forward and nothing is notified. Same state as at other rows. Correct.
- **Describe with the flag, record missing or section malformed:** the existing refusals apply, and re-running the same command keeps the flag. Correct.
- **Silent success envelope:** `notified` and `notice_errors` are non-nil empty slices and print as `[]`, the same shape as before. An empty `heldBack` adds no key. Correct.
- **Notify branch on a halted run:** the `halted` value, the call and the held-back reason rewrite are unchanged inside the `if`. The assignment uses `=`, so the outer variables are set, not shadowed. Correct.
- **Second identical call at Describe:** `rulingID` ignores `noChange`, so it rewrites the same block. Correct.

`decisionRuleCmd`
- `--no-change` absent gives false, present gives true, and it reaches `in.noChange`. Correct.

Row name in every recipe
- arras, darn, sampler and hardener all name the row `Describe`. The tapestry recipe expands its blocks, and an expanded row keeps the plain name `CurrentProducer` holds. The comparison matches.

**Findings**

None.

**Tool calls**
1. `internal/loomrecipe/names.go` (`parseEmbeddedRecipe`) and a search for block expansion: my context showed only the tapestry recipe's block rows, not how they expand.
2. The `readStatus` seam in `internal/loomcli/decision.go` and the places that set `CurrentProducer`: my context lacked where the compared row name comes from.

No throwaway repository was created.
