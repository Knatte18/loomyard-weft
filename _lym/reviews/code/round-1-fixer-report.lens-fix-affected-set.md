```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix covers every member of each set-shaped finding (F1, F2; F4 is a single site).

Findings left unchecked: none.

1. **MEDIUM: F2, guard runs under `--no-carry` still replay cached results.**
   - Changed text: the `TierEnv` condition `tier.TestCache && !tier.NoCarry`, and the new sentences "a --no-carry call … run with `-count=1`" in `internal/gatecli/doc.go`, `internal/gateslot/doc.go` and `template.yaml`.
   - `request.noCarry` is folded into `tier.NoCarry` only for the listed tiers (`internal/gatecli/tiers.go:126`).
   - Both guard paths read the tier afresh from config without it: the `--guards` group at `tiers.go:233-251` (`cfg.Tiers[tierName(number)]`) and `guardStepRun` at `tierrun.go:891-903` (`cfg.Tier(number)`, called from `run.go:667`).
   - So a caching tier's guard run in a `--no-carry` call gets `-skip=^tierN$` and can report `(cached)`, which contradicts the new docs.
   - No test covers it: the new integration subtest runs only listed tiers.

2. **MEDIUM: F2, guard steps in a `--copies` call keep the cache.**
   - Changed text: `run.tier.TestCache = false` in `runTierCopies` (`copies.go`), and the same doc sentences, "a --copies call run with `-count=1`".
   - The clear applies only to runs that go through `runTierCopies`.
   - A guard step runs once, outside the copies (the `GuardStepRunsOnceWhateverTheCopies` row in `copies_test.go`), so with `copiesRun` 0 it takes `runTierCommands` with `TestCache` intact and `NoCarry` false.
   - I did not read the `run.go` branch that sets `copiesRun` for guard steps; this rests on that test's name and on `run.go:742-767` as grep showed it.

3. **LOW: F1, the fix adds new bare config keys.**
   - The new comment lines "A `carry: false` tier, a --no-carry call and a --copies call …" in `internal/gatecli/doc.go` and `internal/gateslot/doc.go` name `carry` bare.
   - F1's premise is that `PATTERN-config-key-names` requires `gate.tiers.<tier>.carry` in new comments.
   - The three `test_cache` sites F1 named are fixed, and my search found no other new bare `test_cache` in a Go comment.

Tool calls (6):
- `git diff main...HEAD` grep of added comment lines: my context lacked the full set of new comment lines for F1.
- `git grep` for tier-run paths, first try: failed on a bad pathspec and returned nothing.
- `git grep`, corrected: my context lacked all callers of `TierEnv` and `runTierCommands`.
- grep for where tier runs get their tier, plus `green.go:625-642`: my context had only `tiers.go:95-154`.
- `tiers.go` and `tierrun.go` excerpts around the guard and vet run builders: not previously shown.
- grep for `guardStepRun` callers, plus `tiers.go:215-229`: not previously shown.
