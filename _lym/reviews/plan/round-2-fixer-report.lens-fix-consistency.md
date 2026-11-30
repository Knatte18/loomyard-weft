```yaml
lens: fix-consistency
outcome: reported
```

Checked whether the fixer's change set still agrees with the sibling cards and decisions around it. One finding.

- **LOW** — card 9 ImpactSummary (`_lym/plan/09-farmwire-conn.md:69`). The edit dropped the "and" after "a new package", so the line now reads "Adds the connection layer to a new package one declared-loop entry and one temporary dead-code allowlist entry". That is not a sentence. The edit replaced "and one declared-loop entry; …" and its new text left out the leading "and". Suggested wording: "Adds the connection layer to a new package, one declared-loop entry and one temporary dead-code allowlist entry".

The rest agrees with its surroundings:
- **Card 11 and the overview:** card 11's pass rule, its new `TestRun` rows and the overview's Shared Decision (`00-overview.md:64`) say the same thing. The older row about a pass whose caller answers with another token (`11-farmserve-serve.md:63`) is a single-candidate pass, so it still fits the new rule. Line 65 hands the real-network "next candidate" test to card 13, whose `TestServerDialsTheNextCandidateAndFollowsAMovedListener` remains.
- **Cards 7, 6 and 4:** card 7 now keeps `runTier` on `runListed`'s empty-scope path, and the `runTier` references in card 6 (line 44) and card 4 (line 36) still hold. Card 7's test setup ("no invocation, so `untrackedBeforeRun` lists nothing") still holds for `runGreenAware` alone, which calls `untrackedBeforeRun` before `retryTier` (`internal/gatecli/run.go:687`).
- **Card 9:** the new allowlist sentences don't conflict with line 37's statement that the server and listener log a failed proof.

Tool calls:
1. Grepped the plan cards for references to `runListed`, the pass and backoff wording, failed proof and the allowlist. The context held only cards 7, 9 and 11 and one span of the overview, not the sibling cards.
2. Grepped `runGreenAware` in `internal/gatecli/run.go` to check that card 7's test setup still holds without the `runListed` row. The context had shown only `runListed`, not `runGreenAware`.
