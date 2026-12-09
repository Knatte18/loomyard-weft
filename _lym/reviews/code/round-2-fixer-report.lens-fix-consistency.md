```yaml
lens: fix-consistency
outcome: reported
```

Task: check the change set (F1 `cmd/lym/main.go`, F2 `internal/gitexec`, F3 the push-ceiling comments) for twins or siblings that no longer agree with the changed text.

Findings:

1. **LOW**, `internal/gitexec/hostgate.go`, `SetHostWaitLimit` doc.
   - The doc still says "limit runs at most once per remote call, and only when a wait stands."
   - After F2, `awaitHost` runs once per loop iteration in `runCoreWithin`. Its wrapper `func() time.Duration { return max(0, (*installed)()-spent) }` calls the installed limit again in each iteration where a wait stands, so a call held by a pause more than once can call it more than once.
   - The production limit is `sync.OnceValue` (`cmd/lym/main.go`), so the cap is still resolved once. The doc's contract for any limit function is now wrong.
   - Suggested fix: say that limit may run once per read of the wait, and that the caller memoizes it when resolving is costly.

2. Everything else agrees with F2 and F3.
   - The `runCoreWithin` doc comment, doc.go's Host wait section and the new loop all say the re-read runs after the mark is dropped and before it is set again.
   - The `PushCeilingKey` doc, the `PushTiming.Ceiling` comment and the template comment all name the same second use.
   - A grep of the repo's `.md`, `.go` and `.yaml` files found no other text on the re-read or the ceiling's second use.
   - `installHostWaitLimit`'s doc matches the new unresolved-worktree behaviour.

Further tool calls (1):
- One grep over `.md`, `.go` and `.yaml` for sibling wording on the host-wait re-read, the cap install and the ceiling's use. My context did not hold the rest of the repository.

No throwaway repositories created.
