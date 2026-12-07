```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fix's change set against its siblings.

1. **LOW** — `_lym/landing/summary.md`, intro paragraph: it still describes the old rule, that the call is "going", while the rewritten bullets below say each caller's own wait is what is excluded.
   - The intro reads: "It now also moves out by the spans in which the run's own strand had a detached gate call going."
   - The "What changes" and "Design decisions" sections now say a wait ends when the caller returns, and that a call joining another strand's run counts for the joiner.
   - A detached run keeps going between two polls, and that time is no longer excluded (`internal/gatecli/detachspans.go`, `CallWaitsIn`: "A call's span runs from its start to its return").

I found nothing else. The package docs, the removed `request.json` strand field and the fixer's timeout docs agree with the code.

Tool calls (no throwaway repository created):
- grep for text on usage-limit deadlines and for `CallWaitsIn`, `request.json` and timeout settings: my context held only the files the fixer opened, not other twins.
- grep for `UsageLimitWaitWithin` and `awaitFixerStrand` callers and the `gatecli` run-directory docs: my context did not show the other deadline sites or all of that doc section.
