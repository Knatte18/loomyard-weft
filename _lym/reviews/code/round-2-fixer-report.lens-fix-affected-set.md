```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix covered every member of the sets behind the review's findings (fix-affected-set).

Unchecked findings: none. F2 is `decision`-class and was not the fixer's to fix.

1. **LOW**: `internal/gateslot/template.yaml` still names the keys bare on comment lines this branch added or rewrote, so F3's set is only partly covered.
   - Line 18, which this fix edited: "run such a tier without shared_build whole".
   - The `gate.gates` comment (line 27): "a diff_only tier, and on the finalize key every tier on a change inside gate.risk.low_paths".
   - The risk comment (line 69): "A high-risk change runs a diff_only tier of any gate key".
   - Evidence: the diff from `ee92ee651` to HEAD shows all three as `+#` lines. F3 rests on `PATTERN-config-key-names`, which covers every comment and doc.
   - `docs/overview.md:1219-1220` also writes `diff_only` bare, in prose this branch added.

2. **LOW**: `_lym/landing/summary.md` lines 28-30 are stale after F1. They say a landing "runs tier1 only over the test classes its change reaches", and that only a project-file or high-risk change still runs it whole. A change selecting classes in more than one test project now runs it whole too.

For F1's code path, the one `diffShare` narrowing site (`narrowTiersByDir`) carries the check. The texts the review named (the doc comment, template line 18, the `doc.go` dotnet paragraph and the summary's first design bullet) all state the rule.

Tool calls:
- `git diff ee92ee651 HEAD`, filtered to added comment lines with bare keys: my context held that search only from before the fix.
- `grep` for texts describing the .NET narrowing: my context lacked the sibling docs.
- `grep` for `diff_only` and low-risk in the docs, pattern and package docs: my context lacked those lines.
