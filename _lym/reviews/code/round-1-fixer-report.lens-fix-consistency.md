```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the round-1 fix change set against its surroundings.

1. **LOW**: `_lym/landing/summary.md` `## Verification`, the test list that the rewritten paragraph relies on ("The in-tree tests listed above therefore count as the proof.").
   - The list was not updated for the tests this round added or extended.
   - It omits the two new `TestRunSession` rows in `internal/farmserve`, which cover the order of the dependency streams and the cache each is kept in.
   - Its `TestLoadConfig` line still says only "`farm.toolchains` loads", but the test now also pins the refusal of a language listed twice.
   - The proof the paragraph points to is therefore understated and stale.

I found no other disagreement. The new `## Design decisions` bullets agree with `## What changes`. The `docs/overview.md` and `docs/gate-farm.md` edits have no stale twin in the package docs my searches matched. Nothing else I saw still depends on a nil spool or on the old frame-cap message.

Tool calls:
1. `git grep` for "cache lacks", "folder lacks", "left out … depend", the nil-spool wording and "listed twice" across the farm packages, the gate template and docs: my context lacked possible twins of the F4, F5 and F10 text.
2. `git grep` for "toolchains", "extra language" and "besides the" in the farm package docs: my context had not shown those doc files.
