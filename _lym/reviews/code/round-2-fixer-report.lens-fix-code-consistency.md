```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1 fix (three restored checks and the corrected `Loosened-Check:` trailers).

Sets left unchecked: none.

no findings

I checked F1's set: the orphan subtest, the no-go-on-PATH refusal, the refusal on a draining or ended server, and both corrected trailers are all present in commit `f6d3f71fb`. A search for the test names and refusal texts found no doc or caller that the change makes stale; `pattern/PATTERN-gate-farm.md:22` cites `TestRunnerMode` for behaviour the change left alone.

Tool calls:
- One `grep` over `.go`, `.md` and `.yaml` files (and `_lym/landing`) for the restored test names and refusal texts, because my context held no search for references to them.
