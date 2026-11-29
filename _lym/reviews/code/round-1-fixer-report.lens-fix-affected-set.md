```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F1 change.

Findings left unchecked: none.

no findings

F1's premise is a single sentence rather than a set of sites. I still searched for other statements of the rule, and the only twin is `_lym/landing/summary.md:14`, which the fix updated. The header comment of `burler-step-fix.md` ("validate an edited change description") and the fix-disposition prose in `internal/burlerengine/doc.go` still agree with the new text.

Tool calls:
1. Searched the repository and `_lym/landing/summary.md` for "fixed differently", "validator refuses/accepts", "validate-description" and "refused text". The parent's search covered only `contracts/` and the summary, with fewer terms.
2. Read the disposition paragraph of `internal/burlerengine/doc.go` and searched the burler code, stencils, `docs/overview.md` and `pattern/` for change-description rules. My context did not hold them.
