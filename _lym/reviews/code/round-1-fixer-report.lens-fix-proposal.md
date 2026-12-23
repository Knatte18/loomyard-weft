```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out as proposed. All three findings are LOW, and I found nothing BLOCKING or MEDIUM.

1. **LOW: `docs/overview.md`, line 1146 and the sentence F9 added after line 2303.** Both tie the restore to a hub start, which F1 made incomplete.
   - Since F1, a dobby re-exec (the replaced-binary path) also restores every run paused before the new process started. It reopens the terminal window when no client is attached.
   - F9's proposed wording, "A restore of a paused run at a hub start runs it again too", predates that change.
   - A reader whose terminal reappears after a re-exec would find no trigger for it. `internal/dobbyengine/doc.go` states the re-exec case.

2. **LOW: the `RestorePaused` field comment in `internal/dobbyengine/loop.go` (F4).** It names only "one with a live agent" as the session left as it is, which reports false.
   - A session with an open paused window also reports false (`pausedWindowNeededLocked`).
   - F1 makes this a common case, since a re-exec while the pause stands hits exactly this.
   - The sibling bullet in `doc.go` names both cases.

3. **LOW: `_lym/landing/summary.md`, "The last check did not run these two changed tests" (F6).** F6's wording points at "the last check", which changes with the next check.
   - This round changed `internal/reedengine`, so a later check may run one or both tests. The description would then say something false.
   - "Run these two by hand" with the two commands, or a sentence naming the check the statement refers to, would stay true.

I built no breaking case for F2, F3, F7 or F8.

No further tool calls.
