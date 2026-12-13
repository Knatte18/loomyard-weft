```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the reviewer's proposals the fix carried out.

**LOW: F1's end of the leftovers now runs before the dump is copied (`internal/runproc/end.go#quitRecord`, `internal/runpusher/holder.go#endHolder`)**

- **What happens:** the proposal puts `runUnits` inside `QuitRecord`, and `endHolder` calls `keepStalledStderr` only after every `QuitRecord` has returned. The holder has already exited by then, so its lock is free while the leftovers are awaited.
- **Concrete case:** a group member or descendant is slow to die on SIGTERM, so `runUnits` waits up to `endGrace` plus `killBound`. In that window a transition's `Start` sees the lock free and spawns a pusher. That pusher's `lockAsHolder` truncates `<target>.stderr`.
- **Result:** `keepStalledStderr` finds no `SIGQUIT: quit`, returns empty, and the dump is lost. The takeover then loses the lock, so F3's warning has nothing to name.
- **Scale:** before this fix the copy ran as soon as `QuitRecord` saw the holder gone. With a promptly exiting child the window grows by about one poll, and with a TERM-ignoring child by several seconds.
- **Evidence:** the order of `QuitRecord` and `keepStalledStderr` in `endHolder`; `runpusher/doc.go` says `Start` spawns when the lock is free, and a holder empties the file once it takes the lock.

I found no breaking case in the proposals for F2, F3, F4, F5, F6, F7 or F8.

No tool calls made and no throwaway repositories created.
