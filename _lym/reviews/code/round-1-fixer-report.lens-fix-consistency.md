```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the round-1 fix change set against its surroundings. I made no edits and created no throwaway repositories.

**Findings**

1. **MEDIUM**: `_lym/landing/summary.md`, "Cold fixer prompt" bullet, was left with the old F7 wording.
   - F7 changed `gatefix-body-darn.md` and `webster-body-verify-fix.md` from "and stop there" to "and do not chase it: fix only the listed failures, then write your reply".
   - Summary line 29 still says "A failure that call reports outside the fixer's report, and that the fixer's edits did not cause, goes in the reply, and the fixer stops there."
   - That is the reading F7 removed. After editing the summary, `lym loom validate-description` needs another run.

2. **MEDIUM**: `internal/gateslot/template.yaml:31` (the F4 text) states a base the code does not hold after F2.
   - It says "Inside a hub comments lints from the merge base with the pair's parent branch".
   - `commentLintBase` (`internal/gatecli/failurereport.go`) first takes the merge base with the merge record's `MergedTip`, and uses the parent branch only when no record names one.
   - `internal/gatecli/doc.go` ("Lint steps") and the summary's `comments` bullet both say this. The template, which hub operators read, disagrees with them after a parent merge where the local parent branch lags.

I checked `docs/overview.md` (lint-step and `lint-comments`/`lint-tiers` passages), the `GateKey.Lints` doc in `internal/gateslot/tiers.go` and the `lint-comments` help; none states anything the change makes wrong.

**Tool calls**
- grep over `internal`, `contracts`, `pattern`, `docs`, `PATTERN.md` and `README.md` for lint-base wording: my context had no repo-wide search for these phrases.
- read of the `docs/overview.md` spans, the `internal/gateslot/tiers.go` `GateKey` span, a grep of `internal/gatecli/cli.go` for "lint" and a grep of the summary for the old wording: the first three were not in my context, and the grep gave the current summary line.
