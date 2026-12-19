```yaml
lens: fix-claims
outcome: reported
```

Task: check the claims in the new serial/parallel paragraph of card 5 against the code at HEAD (lens fix-claims).

no findings

- **Three steps over one hub:** `TestBoltReplay_UnderAReplacedBoardReplayer` has three steps in one `runInOrder` call on one `replayedHub`.
- **Process-wide state:** `RegisterBoltReplayer` edits a process-wide registry, and `logcapture.Capture` redirects the process logger and restores it in the cleanup of the `t` it is given.
- **Capture on the row's own `t`:** this restores the logger before the parallel group runs.
- **The other rows:** in the replaced tests I saw no other row that captures the log or swaps a replayer. `InstallReplay` and `registerHeddleReplay` register once and are never restored.

Tool calls made: none.
