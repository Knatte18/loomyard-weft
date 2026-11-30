```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the changed `_lym/landing/summary.md` line agrees with its surroundings and twins.

no findings

The new line "tier2 is set: `-trimpath -p={parallel} -parallel=12`." matches the following:
- the `lym config gate --print` output;
- the report's `## Answer in brief` and `## Change` sections;
- the rest of the description (title, intro, "The config edits are in the hub's config store", and the tier2 design decision).

A search found no leftover tier2-pending text in `_lym/landing`, the report or `docs/research/README.md`.

Tool calls:
- One `grep` over `_lym/landing`, the report and `docs/research/README.md` for pending-tier2 wording. My context had not searched `_lym/landing` or the README for twins.
