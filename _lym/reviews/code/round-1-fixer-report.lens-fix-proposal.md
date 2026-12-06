```yaml
lens: fix-proposal
outcome: reported
```

Only required sections are checked, so keeping a `## Rulings` section can't fail the format check. I found no case where a proposal is wrong.

Findings: no findings.

What I challenged, per finding fixed as proposed:
- **F4:** the format check lists required sections only and rejects no extra H2, so a `--from` file that keeps `## Rulings` still passes. A blocking case would need a ruling block inside a `--from` file that cannot be copied unchanged, and I found none. The check reports a dropped or changed ruling and not an added one, so a replace can still add a ruling, which matches the proposal.
- **F3:** the format string mixes `%s`, `%s` and `%[1]s`. After `%[1]s` the arguments stay (slug, who), and the `TestParentReviewAnswerVerb` assertion passed in the gate run.
- **F2:** `b.cfg.Slug` is already used unconditionally in the lines above it. At the hard cap the `decision rule` route stays valid, because the scope is closed there too.
- **F15:** the duplicate-finding check compares trimmed ids, while `SettleRulings` hashes the untrimmed finding. The check is therefore stricter than the ID derivation, which refuses more but never lets two rulings share an ID.
- **F14:** trimming `--finding` before hashing changes the ID only for input with surrounding whitespace, and the stored `Finding` was already trimmed.
- **F9:** the commit-error check comes before the not-exist check, so a commit failure that wraps `fs.ErrNotExist` still names the commit way forward. A write error gets `decisionWayRuleWrite`.
- **F6, F1:** I found no case where the new text is wrong.

Not my lens: F10 fixed the blank-label half only, because the board's type labels come from board config and no importable symbol declares them. That is a different change from the proposed one, so the fixer should report it as fixed differently.

Throwaway repositories created: none.

Tool calls:
1. `grep` of `internal/discussionparser/validate.go` and `CheckRecordSections` — my context lacked whether the format check rejects an extra `## Rulings` H2, which decides whether F4's replace can keep ruling blocks.
