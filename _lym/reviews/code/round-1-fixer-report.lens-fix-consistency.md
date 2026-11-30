```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1/F2/F4 change set against its surroundings.

1. **MEDIUM**: the new lines in `internal/gateslot/doc.go` and `internal/gatecli/doc.go` name a config key bare.
   - **Changed text:** "A `carry: false` tier, a --no-carry call and a --copies call keep `-count=1`…" (gateslot) and "A `carry: false` tier, … run with `-count=1` all the same" (gatecli).
   - **Evidence:** `PATTERN.md:17` (`PATTERN-config-key-names`) requires a config key in a comment or doc to appear in full, `<module>.<dotted path>`, so `gate.tiers.<tier>.carry`.
   - The review's F1 was BLOCKING for this same defect and said the neighbouring bare `carry: false` lines are an inferred convention the rule outranks. The fix therefore adds new instances of what it fixed.
   - The `template.yaml` addition sits inside a list that names tier keys bare, so I do not count it.

2. **LOW**: other settings that force a live run were not given the same treatment.
   - **Changed text:** `TierEnv`'s "any other tier gets TestCacheOffFlag, and so does one with NoCarry, whose every run must start its tests", and the matching sentences in both `doc.go` files.
   - **Evidence:** `internal/gatecli/green.go:340` also refuses to carry for `g.noReuse` (`gate.gates.<key>.reuse: false`), `run.tier.Manual` and `gateslot.BilledTier`. Under `test_cache`, all three still get the cache-key flag and can replay `(cached)` results.
   - `template.yaml:26` describes `reuse: false` as keeping the call from "skipping a tier an earlier call already passed over the same clean tree". With `test_cache`, `go test` can now skip the tests anyway.
   - The review's F2 asked only for `carry: false`, `--no-carry` and `--copies`. This is therefore a gap to weigh, perhaps just by stating in the docs that these three keep caching, and not necessarily a code change.

Nothing else disagrees. The `TestCacheOffFlag`, `TierCacheKeyFlag`/`TierEnv`, `runTierCommands`, `TestCache` field and template texts match the code. I found no mention of `test_cache` in non-Go docs outside the template.

Tool calls (1 of 6):
- One Bash call: grep for the `PATTERN-config-key-names` entry and for non-Go mentions of `test_cache`, `no-carry`, `carry: false` and `reuse: false`. My context had only the review's paraphrase of the rule and no search of the non-Go files beyond the template.
