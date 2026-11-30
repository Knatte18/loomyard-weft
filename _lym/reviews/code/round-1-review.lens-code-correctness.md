```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with concrete inputs.

**Per function or branch: the case I ran, and the result**

- `procStartTicks` (proc.go:89-99)
  - Normal stat line: after the last `)`, `fields[0]` is field 3, so field 22 is `fields[19]`. Correct.
  - Fewer than 20 fields: returns `(0,false)`. Correct.
  - A comm with spaces or `)`: `procStatFields` splits on the last `)`. Correct.
  - Process gone, or a non-numeric field: `(0,false)`. Correct.
- `Main` runStart read (tmuxkit.go:137)
  - Own stat unreadable, or not Linux: runStart is 0. Since `started &lt; 0` is never true for a uint64, nothing is marked earlier and the scan behaves as before. This is the intended fail-closed behaviour. Correct.
  - Windows: `procStartTicks` fails on the missing /proc, so runStart is 0, and the scan doesn't run off Linux anyway. Correct.
- `leftovers(dir, runStart)` (tmuxkit.go:248-264)
  - Matched process with started = runStart−1: `earlier` is true. Correct.
  - started = runStart, the same 10 ms tick: `earlier` is false, so the process fails the package (fail closed). Correct.
  - started &gt; runStart: false. Correct.
  - Process's stat unreadable (`startOK` false): `earlier` is false, fail closed. Correct.
  - A process of this run: a child's start tick can't precede its ancestor binary's, so it can never be marked earlier. Correct.
  - A process of an earlier run that forks after this binary started: not earlier. See finding 1.
- `afterRun`'s grace loop (tmuxkit.go:179-184)
  - `left` empty: `ContainsFunc` is false, so it breaks at once. Correct.
  - Only earlier processes: breaks at once with no grace wait. Correct.
  - Earlier and current processes mixed: waits until the current ones exit or the deadline passes. The final `left` holds both kinds. Correct.
  - A current-run watchdog: still waited on for the full grace. That is unchanged from the base. Correct.
- `afterRun`'s kill switch (tmuxkit.go:185-195)
  - Earlier process: killed, machine-finding line written, code unchanged. Correct.
  - Earlier watchdog: the `earlier` case comes first, so it's reported as a machine finding rather than skipped silently. Nothing fails either way. Correct.
  - Current watchdog: killed silently. Correct.
  - Current non-watchdog: line written, code set to 1. Correct.
  - `KillPID` fails: the error is ignored and the line still says "it is killed". This is the same pattern as the base's ignored kill for the current-run branch. Not a new defect.
- `afterRun` socket check and sweep before the scan
  - An earlier run's server: the lymtemp sweep had already removed its socket together with its directory, so neither `checkSockets` nor `sweep` sees it. Only the /proc scan does. This is consistent.

**Findings**

1. LOW, design. internal/testkit/tmuxkit/tmuxkit.go:260-261 (`leftovers`)
   - Summary: whether a process counts as an earlier run's is decided by that process's own start time, never by its ancestry. A process that an earlier run's surviving server, pane shell or watchdog forks after this binary started therefore still counts as this run's. It fails the package, which is the misattribution the change exists to remove.
   - Example: an earlier pane's shell running a loop. Each child it forks inherits a cwd under the reused path (tmuxkit.go:255-257), starts after runStart, and is reported as "left running by the package" with code 1 (tmuxkit.go:190-193).
   - The report's own processes (an idle `bash` and the `tmux` servers) are covered. Only an earlier process that is still forking escapes.
   - Evidence: tmuxkit.go:260-261 sets `earlier: startOK &amp;&amp; started &lt; runStart` per pid, with no check of the parent chain (`ProcPPID`, proc.go:103).

Tool calls: none. My inherited context already held every definition and call site this lens needed.
