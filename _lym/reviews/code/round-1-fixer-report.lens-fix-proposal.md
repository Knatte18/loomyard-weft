```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out (fix-proposal lens).

**MEDIUM: the F4 sentence states a wider false deny than the code has**
- **Changed text:** the shell-edit row comment in `internal/shellguard/rows.go` ("Any argument word ending in c, e, r, p or E, such as node -r or perl -c, counts as an inline script flag"), and the matching sentence in `internal/shellguard/doc.go` ("Any argument word ending in c, e, r, p or E counts as an inline script flag, node -r and perl -c included").
- **Problem:** only a single-dash flag word counts, not any argument word.
- **Evidence:** `inlineScriptFlagPattern` is `(-[A-Za-z0-9]*[cerpE]|--(eval|print))([[:space:]=']|\\")`, so it needs a leading `-` followed by letters or digits. In `node server; grep writeFile x`, `server` ends in r but is not matched, so the command is allowed, while both sentences say it is denied. The wording came from F4's `fix` key. The comment on `inlineScriptFlagPattern` itself says "Any argument word of that shape" and is correct. "Any single-dash flag word ending in c, e, r, p or E" would be accurate.

I built no failing case for the F1, F2, F3, F5 or F6 proposals.

Tool calls: none.
