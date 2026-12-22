```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1–F6 fix change set against sibling callers, tests, docs and cross-references.

**Sets left unchecked:** none for F1, F2 and F3. F4, F5 and F6 are single-site findings, so there was no set to rerun.

**Findings**

- **LOW.** Changed text: `gatefixer.StopEnded` and its two callers, `await.go` and `recoverbatch.go` `awaitTerminal`.
  - A finished webster helper that is stopped by a reclaim path instead of being awaited is still never recorded.
  - These paths call `StopStrand`: `runplan.StopRecoveryStrands` (also reached through `websterengine.RemoveRecoveryStrands`), the fixer loops in `strand.go:50-57`, `reclaimEntryTimeStrands` (`runlevel.go:280-306`) and `beginbatch.go:389`.
  - `recordStop` leaves a `running` record whose output files exist untouched and reports nothing, which is the mechanism F1 describes.
  - The window is narrow: the awaiting process has to die after the report or reply is written, and then a run restart or reset reclaims the strand instead of `recover-batch` or `fix-verify` attaching to it.

Nothing else disagrees:

- The other callers that start a session and never wait on it (dobby, relay, intake, triage) run on runners with no session-end hook. `TrackSessionUsage` is wired only in loomcli, battencli, webstercli and gatecli, so the change leaves no sibling behind there.
- `UsageRecorder` is the only writer of session records through `RecordSessionUsage`, so F2's kept start covers every write.
- `docs/hub-view.md` and `docs/design/gui/spec.md` name only the pricer and price-table causes, but they describe the hub view, not the cost report's warning.

**Tool calls**

1. grep for the price-table and unpriced wording: the other places stating the warning's cause were not in context.
2. grep for `Start`/`StartSession` callers, and the `fixer.go` `Stop`: the sibling unwaited sessions were not in context.
3. grep for `TrackSessionUsage`/`SetSessionEnd`: which runners report session ends was not in context.
4. grep in `looparm.go`: what its tracked runner serves was not in context.
5. grep for session-record writers: F2's writer set was not in context.

I created no throwaway repositories.
