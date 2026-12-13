```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, rerunning the set searches behind F18–F23 to check the card edits cover every member.

Unchecked findings: none. F21 and F23 were checked from context without a new search, and card 9's `tier0` test was not opened.

**LOW: `_lym/plan/12-webster-reset-host-run.md`, "The records push" (F19(2)'s set of unconfined code-HEAD reads).**
The records-only push still reads the code worktree's history from HEAD, in-process and unconfined. Neither the new text nor its Bounds say so.
- With `push.CodeCeiling` empty, `PushRun` calls `landingCodeCeiling` before it calls `PushPairAnchored` (`internal/pairteardown/handover.go:109-113`).
- That calls `UnsettledLandings(l)`, which reads the pair's landing commits off the code worktree (`internal/fabricengine/landing.go:139-148`). It can also run `gitrepo.New(l.WorktreePath())` ancestry reads.
- The card leaves the code side out of the push but does not tell `PushRun` to skip this derivation when `RecordsBranch` is set, although the ceiling is then unused.
- The new Bound, "the push's other reads still follow the records HEAD", covers the records HEAD only. A tent-planted link at the admin dir's `HEAD` is therefore still followed by the host, and a failed read here would fail the records push.

No other gaps found:
- **F20:** the `ActionPush` runner sends `Ref`, which is `facts.Branch` (`internal/fabriccore/pushside.go:331`, `internal/fabricengine/runners.go:617`). The one other HEAD-following push on the pair's records path is `retryWeftPush`, which the card replaces.
- **F19(2):** the `websterengine` reset path reaches git through `geom.git()`, or through `dirtyTrackedPaths`, which the card already moves behind `Git`.
- **F18:** `merge-in` has no sync fetch or upstream fast-forward, since those belong to `MergeRule` alone.
- **F22:** the `tier0` tests that need repository layouts are in cards 5, 11 and 14, and all three now write them by hand.

Tool calls:
1. Grepped the plan cards for `tier0` and `fabricengine` for push call sites; my context did not list either set.
2. Grepped `websterengine/reset.go` and `runwrites.go` for direct git calls and read `fabricSync`; neither file was in context.
3. Grepped `fabriccore` for `ActionPush` and read `UnsettledLandings`; neither was in context.
4. Grepped the records sync's helpers for code-HEAD reads; `statusPushRequest` and the `mergestate.go` probes were not in context.
