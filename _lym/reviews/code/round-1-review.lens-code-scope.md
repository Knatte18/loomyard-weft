```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the review range to the decision that asks for it, and each decision to the changes that build it.

**Changes in the range:** none. HEAD is `a13411626`, the same commit as the review base, so `git log` and `git diff a13411626..HEAD` are both empty. No change goes unrequested.

**Decisions and the changes that build them:**

1. Goal, "Idea" (keep a warm .NET working tree per hub): no change builds it. Per the record's later "Close as no-build" entry, this is correct.
2. Goal, "Measure a cold .NET tier run on the farm first, and build this only if the build time dominates": no change builds it. It is a condition, not a code change. The measurement was attempted: the lym-csharp run `20261204T083801Z-tier2-2011306.json` shows the farm run on septim ending with exit 1 at restore.
3. Goal, "re-measure the build time once a .NET tier runs on the farm before building this": no change builds it. It is a gate on building, and no building happened.
4. Added entry "Measurement calls": no change builds it, because it only asks for calls that read the checkout. The farm cold call and the local call both have run records. The warm call was not made, and the later added entries supersede it.
5. Added entry "Measurement calls after the farm reconnect": no change builds it. It is satisfied by run `083801Z` (farm on septim) and its local rerun `083812Z`.
6. Added entry "Close as no-build", which wins. It asks for no warm tree and a stop report carrying the local figures (9.1 s and 11.4 s, 138 of 138) and the farm restore failure. The diff builds no warm tree, which matches. The stop report is `_lym/landing/summary.md`, and it carries 9.1 s, 11.4 s, 138 of 138 and the `NU1301` restore failure as the reason. Two points on whether it lands:
   - The entry names no repository file. The board body's precedent of a `docs/research/` report is not what the entry asks for, so a missing repository file is not a scope finding.
   - An empty task branch makes no landing commit: `internal/landingshed/finalize.go:728` says a merge that is already up to date makes no commit, and `internal/landingshed/pullrequestmode.go:122` refuses a PR for an empty landing. So the report lands only through the run's landing record, not in code history. Whether that satisfies "land" is a reading of the answer key, which the rubric does not let this lens flag.

**Findings:** none.

**Tool calls:**
- One grep of `internal/landingshed/*.go` for how an empty task branch lands. The manifest covered PR mode but not the local merge path.

No throwaway repository was created.
