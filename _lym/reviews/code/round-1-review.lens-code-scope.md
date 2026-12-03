```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Decisions** (goal points of the board entry's `## Idea`; the record has no `Added after Discussion` entries):
- G1: by default, admission front-loads each five-hour window, so a fresh window takes sessions as fast as its limit allows instead of spreading the forecast burn evenly to the reset.
- G2: the rule is documented in `docs/reference/claude-accounts.md`.
- G3: once the change lands, the stopgap keys (`claude.pacing.horizon=2h`, `claude.pacing.five_hour_target=100`) come off Neve's machine layer.

**Per change:**
- C1, the shipped default horizon goes from `5h` to `1h` (`internal/shuttleengine/claudeengine/pacing.go:82`, `template.yaml:28`): traces to G1. The entry's first example is "count the burn over a short span early in a window and up to the reset only near its end". `forecast.go:67` already sets the horizon to `min(resetsIn, pacing.horizon)`, so the shorter default delivers that example.
- C2, the reference doc gains the front-loading rule and new worked figures (`docs/reference/claude-accounts.md:140-148`, `:156-157` in the diff): traces to G2.
- C3, one added line in `docs/overview.md:531`: forced by C1, since the overview describes the forecast.
- C4, the `PacingConfig.Horizon` comment (`pacing.go:46-47`) and the package doc (`doc.go:141-142`): forced by C1, since both describe the default horizon's behaviour.
- C5, `config_test.go:82` expects `1h`: forced by C1, since `TestLoadConfig` asserts the template's values.
- C6, `forecast_test.go` rows and their inputs and expected values move, a half-hour-before-reset row is added, and the test's doc comment gains a line: forced by C1. The rows read `templatePacing`, so the shipped horizon sets their expected forecasts. The added row keeps the reset cap covered; the old first row covered it only because 4h was under 5h.
- C7, the template comment now says why the horizon is short: forced by C1, since the key's own comment documents its default.

**Per decision:**
- G1: built by C1.
- G2: built by C2, with C3, C4 and C7 forced alongside it.
- G3: no change in the diff, and correctly so. The entry orders the removal "once it lands", and it is a machine-configuration step outside the repository, so the committed diff cannot carry it. `_lym/landing/summary.md` (Design decisions, last bullet) defers it to after the merge. It is not a deviation from the amended entry and not an unrecorded parent correction, so I raise no finding.

**Findings:** none. Every change traces to G1 or G2 or is forced by C1, every goal point the diff can carry is built, and the range has no `Pattern-Departure:` trailer to judge.

Tool calls: none. I made no throwaway repository.
