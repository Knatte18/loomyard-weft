```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code this round's fix changed (lens fix-code-correctness).

no findings

What I traced:
- **New-stop detection (`resumeRestep`):** a second stop at the same key moves the status file's mtime, which starts a fresh watch. `lym loom start` only reads the status file, so a refused spawn does not reset the attempt count or the backoff.
- **Locks, backoff and cancellation:** a lock read error reads as held, so nothing spawns. A zero probe leaves the interval at zero. A cancel during spawn still ends the call through `cancelErr`.
- **Live strand:** a successful `start` over a failed run with free locks means a driver was spawned or resumed. A live, unparked driver gets a refusal, which counts as an attempt.
- **Memory and `HaltQuiet`:** `Written` and `Interval` survive the save and load round trip. `childHaltQuiet` passes the mtime from the same judgment that produced `records.Child`.
- **Tests:** each added or changed assertion failed under its matching break in the parent's two red-check runs.

One note outside my lens, not a finding: with the 30 s default probe, the five attempts are used up about 7.5 minutes after the first. An llm driver still live and unparked after that gets no further re-step for this stop. Before the fix, that live strand blocked the re-step entirely, so the fix does not make it worse.

Tool calls (1 of 6):
- One `grep`/`sed` over `loomcli`, `haltfacts.go`, `seed.go` and the `NoticeProbe` setters. My context did not show whether `start` rewrites a failed status file, or the probe's value.

No throwaway repository created.
