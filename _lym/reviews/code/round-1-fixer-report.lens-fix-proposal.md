```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals behind F1, F2 and F3, all three fixed as proposed.

**LOW** — `_lym/landing/summary.md`, the `Design decisions` count bullet. The F2 proposal reworded only the first sentence, so the two sentences after it now overstate.
- "A fixer that was lost and retried counts too" is false for the case F2 fixes. A fixer whose spawn failed is marked lost by the next call (the review's F2 Issue text; `resumeFixers` goes to `probeUnrecordedFixer`, which sets `outcomeLost`), has no `Record`, and is now not counted. It holds only for a lost fixer whose strand was recorded as started.
- "A first stop on a three-rung ladder says 3, and a re-entry that fails again says 4" likewise holds only when every spawn was recorded.

I found nothing wrong with the F1 or F3 proposals:
- **F1:** `stopReason` collapses whitespace and `clipBytes` keeps the last 300 bytes, so the appended log path stays unless the path itself nears that length. A dirty tree appends nothing. The report is passed by value, so `verify-gate.yaml` and `out.Report` are unaffected.
- **F2, the code:** the one other way to get a fixer with a started strand and no `Record` is a crash between start and save, which the review accepts.
- **F3:** the new sentences agree with the rest of the doc comment, including the watchdog line.

Tool calls (1), no throwaway repositories created:
- `grep` of `stopReason`, `truncateCause`, `probeUnrecordedFixer` and `Fixers =` in `internal/weaverengine`: my context lacked the clipping chain's caller and the unrecorded-fixer probe.
