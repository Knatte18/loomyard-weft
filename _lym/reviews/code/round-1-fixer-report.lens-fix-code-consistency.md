```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1–F3 change set.

**Findings whose set I left unchecked:** none.
- **F1:** the changed helpers and constants have no other test users. Within the test, the only other joins that now depend on the 5s cap are in steps 2–3. Their assertions hold whichever join passes the cap, and the test awaits the live strand on its own.
- **F2:** no other copy of the config-value rule turned up in `contracts`, `internal`, `pattern` or `docs`.
- **F3:** the `**Blast radius:**` line is the only site.

**Findings**

1. **MEDIUM.** Changed text: `contracts/stencils/loom/loom-rubric-plan-review.md:89-91`, "against the limits the key's template comment states".
   - **Summary:** on a hub without lym's source, the reviewer may have no way to read that comment, including for the bullet's own example, `claude.keep_warm_cap`.
   - **Evidence:**
     - `lym config claude --resolved` overwrites a scalar value's line comment with the layer note (`internal/yamlengine/layers.go:682`), so it prints `keep_warm_cap: 250s # template`.
     - `lym config claude --print` errors in this worktree with "not configured".
     - This hub's `_bolt/_lym/config/claude.yaml` holds only the `pacing` overrides, with no `keep_warm_cap` line or comment.
   - F2's `fix` flagged this invocation as unverified, and the parent's reads show no read-only view that prints the comment. If the parent keeps the wording, the fixer-report should say so.

2. **LOW.** Changed text: the same bullet, whose unchanged tail now follows the new branch.
   - **Summary:** the next sentences still assume there is validation code to point at.
   - **Evidence:** "A value that validation refuses is a finding naming the key, the value and the check that refuses it; its fix is a value the check accepts". In the new template-comment branch the reviewer has no check to name, so a violation found that way does not fit the finding the bullet describes. Wording such as "the check or the stated limit that refuses it" would cover both.

Extra tool calls:
- One grep for other test users of `brokerKeepWarmCap`, `brokerCallWindow`, `newBrokerHub` and `KeepWarmFloorStamp`, and for other copies of the rubric wording. My context held only the changed files and no repository-wide search for either.
