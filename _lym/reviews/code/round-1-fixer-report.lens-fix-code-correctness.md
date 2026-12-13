```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fix added or changed.

**LOW: `quitRecord` / `endHolder` (`internal/runproc/end.go`, `internal/runpusher/holder.go`): ending the leftovers now delays the stacks copy while the lock is free.**

- `QuitRecord` now runs `runUnits(units, latest)` before it returns, and `endHolder` calls `keepStalledStderr` only after that.
- The lock is free once the holder has exited.
- If a leftover child is slow to exit on SIGTERM, for example in uninterruptible IO, the window runs to `endGrace` or `endGrace + killBound`. Before the fix it was about one poll.
- A pusher that takes the lock in that window truncates the stderr file (`lockAsHolder`, `os.Truncate`).
- The content check then finds no dump, so `stacks` is empty and the holder's stacks are lost. This happens in the hung-child case that F1 targets.
- Nothing is misnamed.

I found nothing else. I traced these:
- `quitRecord` with a failed send, ESRCH, a failed stats read, a leader that outlives the grace, and a group that is empty or surviving after the leader exits.
- `endHolder`'s handling of `leftErrs`.
- `lockOrTakeOver`'s deferred warning on each return path.
- `keepStalledStderr` with a missing, unreadable or dump-less file.

The fixer's red-check output shows that the new `TestQuitRecord` rows and the new takeover row fail with their code broken.

`GOOS=windows go vet ./internal/runproc ./internal/proc` passes, so the `syscall.ESRCH` use in `end.go` compiles there.

Tool calls:
- `GOOS=windows go vet` on the four changed packages: my context had no Windows compile result. It failed in a cgo dependency (`quarry`), so `runpusher` and `websterengine` are unchecked for Windows.
- `GOOS=windows go vet ./internal/runproc ./internal/proc`: the rerun without the cgo-dependent packages.

I created no throwaway repositories.
