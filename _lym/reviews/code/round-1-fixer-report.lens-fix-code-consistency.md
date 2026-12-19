```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F2–F8 fix change set.

**Findings whose set I left unchecked:** none. F1 is outside the change set, and F6 and F7 rest on single sites the parent already searched or read.

1. **LOW**: `_lym/landing/summary.md`, the "A tier can watch paths" bullet (F4).
   - The bullet was left as it was. It says a `card`, `diff` or `own` key runs the tier whole on a matched file "and runs no test of it otherwise", and names only the unreadable-change case as another whole run.
   - The code now also runs an untouched tier whole under `--no-carry` or `carry: false` (`internal/gatecore/watchpaths.go`, `case tier.NoCarry`).
   - `gatecli/doc.go`, `template.yaml`, the `Tier.WatchPaths` comment and `PATTERN-test-speed` got that clause; this twin did not. Run `lym loom validate-description` after editing it.

2. **LOW**: `pattern/PATTERN-test-speed.md:17` (tier table) and `docs/benchmarks/running-tests.md:42` (F4).
   - Line 17 says a task key runs tier5 "only for a change `gate.tiers.tier5.watch_paths` matches". `running-tests.md:42` says "A task's gate runs it only when the change touches a path the tier's `watch_paths` names".
   - Both now contradict the sentence the fix added below line 99 of the PATTERN file: "A call under `--no-carry` runs it whole on any change."

No other twins turned up: all `taskChangePaths` callers use the new wording, and no old warning or way-forward text remains. My searches showed no deploy-signing statement that still omits the release gate and contradicts it. The remaining "before it signs a release" sites agree with the fix.

Tool calls:
- grep for tier-rule wording (F2): my context did not hold the repository-wide set.
- grep for "runs no test" and release-signing wording (F4, F5): the parent's searches predate the edits and used narrower patterns.
- grep for deploy-signing twins and the old warning and way-forward text (F5, F6, F8): not searched after the edits.

I created no throwaway repositories.
