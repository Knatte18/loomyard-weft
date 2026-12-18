```yaml
lens: fix-proposal
outcome: reported
```

no findings

I tried to build a wrong case for each proposal and could not:
- **F2, stand-in record wait.** `eventuallyAt` on `g.record` wakes on appends, because `fswatch` delivers write events (`fswatch.go:33`, `:112`). If the record file doesn't exist yet, `watchNearest` watches the nearest existing ancestor.
- **F2, gate wait record.** `awaitChange(f.waitDir, nil, …)` is valid, since an empty `names` delivers every entry's event (`fswatch.go:34`).
- **F2, fresh-run wait.** The condition calls `rig.currentRun`, which itself waits through `eventuallyAt` on the same file. The nested wait is bounded and can't deadlock, because the outer watch only wakes the outer loop.
- **F5, fallback poll.** `watching` stays `""` while the watcher is nil, so each iteration retries `watchNearest` and the wait recovers once a watch can be set. The 10 ms `time.After` is created per iteration, which is harmless.
- **F1 and F3/F4 text.** The restored step matches the pre-cut text, and the summary now says "Four". The "four" matches the remaining dropped-step bullets: SIGTERM and passed lease, never-starts, and env, with the dotnet bullet removed.

Tool calls:
1. `grep` over `internal/fswatch/*.go` for event kinds and `names` handling, because my context lacked `fswatch`'s event semantics.

I created no throwaway repositories.
