```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1–F3 change set against its siblings and twins.

no findings

I checked these against the changed text, and they agree:
- `docs/reference/claude-accounts.md`: the seven-day sentences, the worked example and "At a usage limit", including the anchor link.
- `pacing.go`: the `Horizon` comment.
- `template.yaml`: the `horizon` comment.
- `doc.go`: the pacing paragraph. "The target sits close to the limit." carries no "without reaching it" claim.
- `_lym/landing/summary.md`: the table and the remaining design bullets.

Tool calls (2 of 6):
- `git grep` for twin phrasings across tracked non-test files: my context only held the parent's narrower phrase search.
- `grep -B22 -A14` on `internal/shuttleengine/claudeengine/doc.go`: my context had not shown its pacing paragraph.

I created no throwaway repositories.
