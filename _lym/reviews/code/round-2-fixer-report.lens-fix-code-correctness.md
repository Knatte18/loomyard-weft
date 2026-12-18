```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix through the fix-code-correctness lens. The fix changed no code and added no tests. It only rewrote the design bullet in `_lym/landing/summary.md`.

Findings: no findings.

- Code: no function, branch, signature or caller changed, so there is nothing to run step by step.
- Tests: no test was added or changed, so nothing needs a red-check.
- Claim check: the new bullet says a strand that appears after a `none` revived marker is revived only at the next status write or due re-step, which never comes for a hand-back halt. That matches the review's description of `HaltQuiet` (treats any found marker as a spent revive) and `reviveDeadDriver` (writes `none`, leaves it when a strand later reads live). This comes from the review text. I did not open the code.
- Sibling bullet: the summary's line 30–32 bullet says "A strand found dead after a `none` marker is still revived once." That overlaps the new text, and the new text is the narrower, correct one. The older sentence covers only a strand that was live at the first pass and died later. I read the two as consistent, not contradictory.
- Validator: `lym loom validate-description` returned `ok: true`.

Further tool calls: none.
