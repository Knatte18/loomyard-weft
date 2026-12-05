```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1 change in `darn-fragment-report.md` against sibling text for agreement.

No findings.

- The new no-runner branch uses the same `lym creel post --parent --expect-reply "<text>"` call as the rule-conflict branch, and "end your turn to wait" matches the sentence two lines above it.
- Its no-parent fallback, "run the program yourself from your own pane under every standing rule", agrees with line 18 ("Every rule the body does not name still holds").
- The operator-runner passage that follows is unchanged. It still covers only a body that names the operator, so it does not overlap the new no-runner case.
- A grep of `contracts` for "names no runner", "who runs" and "standing rule" found no sibling passage that restates the rule-conflict and no-runner case, so no twin was left stale. The only other hits were the two `standing-instructions.md` header comments, which are unrelated.

Tool calls:
1. grep of `contracts/**/*.md` for the runner and standing-rule phrases. My context held only the one changed file, so I needed this to find any twin text elsewhere.
