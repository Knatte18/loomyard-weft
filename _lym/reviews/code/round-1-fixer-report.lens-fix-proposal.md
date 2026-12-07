```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fix carried out (F1, F2, F3).

no findings

- F1: every shipped entry satisfies the new checks. Go's empty `rejectedBodyWay` is exempt through `namesRejectedBodies`.
- F2: `gate` is a one-word value, which is what `internal/summaryparser/description.go:61` requires, and it names what a wrong `planparser` seed or `planglyph` check would break.
- F3: the only format site that printed the raw id (`handle.go:465`) now uses `displayName`. Every `alphabetCodes` entry sets it, and my context shows no test asserting the old wording.

Tool calls:
- `grep` for "blast radius" in `internal`, `docs` and `pattern`: my context lacked the rule for the line's allowed values.

No throwaway repository created.
