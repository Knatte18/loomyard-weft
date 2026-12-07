```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F1/F3/F4/F5/F6 code changes.

**LOW** — `internal/dobbyengine/runnotice.go`, the `nudgeTakesIdle` branch of `runNotice` (F6). Because no key is recorded now, one failed read on any later probe tick of a held episode sends the quiet notice, even though the nudge still takes the stall.
- Case: at `full`, tick 1 holds the notice back. On tick N of the same episode, `KnockOff.Level` or `KnockOff.DeclaredWait` errors once.
- `nudgeTakesIdle` then returns false (`nudge.go`: `if err != nil || …` and `return read && !waiting`).
- `runNotice` goes on to `offerPiecer`, `batchEvent` or `deliverRunNotice`. A level-read error affects only the knock-off seam, while `Piecer.Level` is a separate read, so a piecer can start for an episode the nudge owns.
- Before the fix, only the episode's first tick was exposed, since the key was kept after it.
- The new comment in `doc.go`, "at which the nudge would no longer take the stall", does not cover an unread seam.

No other findings:
- **F1/F5:** `endWait(agent)` runs under the same record helpers. A failed record write returns the error, and the mailbox message is retried. A failed dispatch after the wait is dropped retries the newer notice straight to the orch. `forwardPost`'s earlier `endWait(message.From)` is keyed on the program sender, so it leaves the agent's wait alone.
- **F3:** the caller checks `err` before `mailed`. The clone leaves the plan's slice untouched, a missing slug reads as not draft, and the stored fingerprint matches the next tick's plan over the same members.
- **F4:** the new row was seen to fail with the `!waiting` guard removed.

Tool calls:
1. One grep over `mailbox.go`, `relay.go`, `module.go` and the `.Notice` uses: my context lacked `forwardPost` and `updateRecord`.
