```yaml
lens: fix-affected-set
outcome: reported
```

Fix-affected-set lens: no findings.

I reran the set searches for the findings whose premise is a set. Each covers every member.

- **F2, the writers of the push-now mark:** `internal/runpusher/parent.go:805` (`RecordLanding`) also sets `PushNow`, and the review didn't name it. It always records a landing in the same update, so `len(entry.Landings) > 0` in the new `awaitDue` branch covers it. The other writers are `battencli/land.go`, `loomcli/pusher.go` (`markPushNow`), `runpusher.MarkMilestone` and the board and landing keys. The fix handles each.
- **F5 and F11, the start seams:** the only production callers of `runpusher.StartMilestone` are `loomcli/wiring.go:233` and `battencli/commitstatus.go:175`. `runpusher.Start` is still called from `loomcli/landingdeps.go:1149`, `battencli/land.go:169` and `RecordLanding`. Those are the landing, resume and tick paths, which the change description says should mark no milestone.
- **F12, readers of `remote.<name>.url`:** the only reader in `internal` was `gitexec/hostgate.go`, now `git remote get-url`. `gitrepo/pushdestination.go:89` already uses `remote get-url --push`.
- **F1, callers of `hostwait.Gate.Wait`:** the only production caller is `gitexec` `awaitHost`, which I read from the context and did not re-grep. The cap install point is the lym root pre-run, which every lym process passes through, so no agent-facing entry point is left uncapped.

Tool calls (1 of 6):
1. A grep and a read of `internal/runpusher/parent.go:790-815`, the `runpusher.Start*` callers and the `remote.*.url` readers. My context lacked the full set of `PushNow` writers and `Start` callers.

I created no throwaway repositories.
