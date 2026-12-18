```yaml
lens: fix-proposal
outcome: reported
```

Task: apply the fix-proposal lens to the fixes carried out as the review proposed them (F5, F7, F8, F10, F11, F12, F13 and the proposed test rows of F9), and to the proposals that touch F1, F2 and F3.

**Findings**

1. **LOW** — `_lym/landing/summary.md`, "Figures" (F12). The low end of the per-pass range was set to 287 MiB by copying the note E3 figure. The review asked to settle it to "the ps reading". No `ps` reading was re-taken or cited, and 283 may be the right reading. The sum check allows either value: 361 + 4 passes = 1536 MiB leaves 1175 MiB across the passes, which fits a low end of 283 or 287. The summary now agrees with note E3 but is not confirmed against the source it names.

2. **LOW** — `_lym/landing/summary.md`, "What changes". The cancel bullet still says only that the pass watches the cancel lock. It does not mention the new check in `driverStep` that ends the pass's context when a step fails while a cancel holds the lock. It also does not mention that the bootstrap child runs under the pass's context. Only the "Open risks" bullet mentions the child. A reader of "What changes" gets a stale picture of how a cancel reaches the pass.

3. **LOW** — `internal/battencli/inprocess.go` `endPassOnCancel`, as called from `driverStep` (F3, own change). The check runs once, when `Step` returns an error. A cancel whose lock is taken just after that read still sends the failed step to `handBackFailure`. The window is much smaller than the 30 s the review described but not closed. The summary's open risk now describes lock-wait timeouts and no longer names this residual race.

4. **LOW** — `internal/battencli/wire.go`, `exec.CommandContext` (F2). The default cancel behaviour is SIGKILL of the bootstrap child only. Its own descendants, if they are not registered in `runproc`, are not reached, whereas a group `End` reached them before. I found no `Spawn` call that passes a context derived from something other than the pass's.

I found no case where the F5 in-process record check is wrong, and no regression in the F10 held-exit retention.

On F1, skipping `SetGateSlug` does not change `ExemptAll` or the parent-lock exemption, so it makes no behaviour worse than before.

Calls made:
1. `grep -rn "\.Spawn(" internal/battenshed/*.go` — to see what context reaches the bootstrap `Spawn` seam; my context did not show its callers. Result: all three callers pass a `ctx`, but I did not trace it back to the pass's context.

No throwaway repositories were created.
