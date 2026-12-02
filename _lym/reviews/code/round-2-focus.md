---
round: 2
focus:
  - "internal/gatecli/tierrun.go `narrowedSteps`: when every package of an invocation would go to covered tiers' shares, does the covering tier's own command (such as `go vet {targets} && go test ...`) still run over those packages, and do the doc comments, `internal/gatecli/doc.go` and `_lym/landing/summary.md` agree with that behavior?"
  - "internal/gatecli/testtargets_test.go `TestRunInvocationsCoveredTierShares`: does the tier passed to `tiergate.Require` fit PATTERN-test-speed for a test that runs commands through the platform shell, and do the rows still pin the behavior their names state?"
  - "internal/gatecli/tierrun.go `cachedCoveredTiers`: can a covered tier whose command lacks `{args}` still be admitted so that its share drops the caller's words after `--`, the watch skip or the held tests' skip, and do its doc comment, `doc.go` and the summary state the admission condition?"
  - "internal/gatecli/tierrun.go `runTierCommands` and `tierCommandEnv` doc comments, `internal/gateslot/tiers.go` `Covers` field doc and `internal/gateslot/template.yaml` `covers` text: does each describe which command and environment a covered caching tier's packages run under?"
---

The focus lists the sites the first round's findings touched, so a reviewer checks that the changes there are correct and consistent.
