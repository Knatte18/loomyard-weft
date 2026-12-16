```yaml
lens: fix-proposal
outcome: reported
```

Checked, through the fix-proposal lens, the reviewer's proposals that the fixer carried out as proposed. I built a concrete case against each one where I could.

**[MEDIUM] F1 — the run relay reading `AUTONOMY` clashes with the module's own sender** (D5, the text added after "keeps a creel client signed `AUTONOMY`")
- The proposal has the run relay act as `AUTONOMY` and read that mailbox for seven days after the last taken-over entry.
- D6 has the module sign every mail `<shortname>:AUTONOMY` from the first tick, so two in-process clients in one dobby share one program name.
- Case: the orch replies to a module mail, such as a release offer or a hand-on. Creel sends the reply to the original's sender (`internal/creelengine/reply.go:50`), which is the shared `AUTONOMY` mailbox.
- D5 says the run relay leaves that reply to the fallback sweep, so the sweep moves the orch's own reply back to the orch.
- The run relay's `MarkHeld` also marks every held message under that name (`internal/creelengine/fallback.go:32`), so module mail gets tended by a reader that never handles it.
- Either the module needs a sender distinct from the old program, or the takeover client needs a name that is not the module's.

**[MEDIUM] F1 — the seven-day read for older binaries cannot be reached** (D5's "A run's post an older binary still sends to `AUTONOMY` …" and "reads the mailbox for seven days …")
- The same fix also says the module writes no `autonomy/tick.json`.
- An older binary's `orchroute` sends a run's post to the module only while that tick record is fresh (`internal/orchroute/runpost.go:129-130`).
- With no tick record written, every older binary's post goes straight to the orch, so no such post ever reaches the `AUTONOMY` mailbox.
- The seven-day period and the "handled the same way" sentence therefore describe a path that does not exist. The mailbox read only needs to last while taken-over entries remain.

**[MEDIUM] F2 — "refuses while any triage record stands unconcluded" can stop triage with no word to anyone** (D8 Triage bullet, with D6's drop rule)
- Under the proposal, a record whose strand is dead but which the dobby never concludes still refuses the verb. For example, its attempt directory is unreadable or its conclusion fails.
- D6 treats a refusal "because the same work already runs" as a drop, keeping the notes fresh.
- Case: the conclusion fails on every tick. Each tick then lines the notes again, the verb refuses again, and the item is dropped again.
- Nothing reaches the orch, and triage stalls for good.
- The fix needs the conclusion's failure, or a record past its deadline, to reach the orch rather than count as work already running.

I checked the remaining proposals carried out as proposed and found nothing against them: F4, F5, F6, F7, F8, F9, F10, F11, F13, F14, F15, F16, F17, F19, F21, F23, F24, F26, F27, F28, F29, F30 and F31.
- F12 holds: the sweep gate today is `darn-from-note` answering lym (`internal/dobbyengine/triage.go:368-370`), so "only where `note-to-task` answers `module`" keeps today's behaviour, override included.

Tool calls:
- I read `sweepTakes`, the `AUTONOMY` name in `internal/agentname`, and `orchroute`'s tick read, to test F12's sweep gate and the F1 reach of older binaries. My context had neither function's body.

I created no throwaway repository.
