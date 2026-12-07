```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. For each function and branch the diff adds or changes, I ran one concrete input and checked the result.

**Per function or branch: the case I ran, and whether it is correct**

- `languageconfig.Load`, the `rename_checks` branch:
  - A board file without the key: the template supplies `[]`, so the result is a non-nil empty list. Correct.
  - A scalar value: `stringList` refuses it and names the key. Correct.
- `RunRenameCheck`:
  - Exit 0: returns `(0, out, nil)`. Correct.
  - Exit 3: returns `(3, out, nil)`. Correct.
  - Timeout: `ctx.Err` is set, so it returns `(-1, err)` with the deadline wrapped. Correct.
  - Spawn failure: returns `(-1, err)`. Correct.
  - Shell killed by a signal from outside (for example the OOM killer): `ExitError.ExitCode()` is -1 and err is nil. The refusal then reads "exited -1" when nothing exited. Misreported; see finding 2.
- `CheckRenameTools`:
  - Nil checks: nothing runs, returns nil. Correct.
  - Failure on the second of three checks: stops there, and the error names the command, the directory and the code. Correct.
  - err non-nil: wraps both `ErrRenameToolUnrunnable` and the cause. Correct.
- `outputTail`:
  - Empty or whitespace-only output reads "no output". Correct.
  - Exactly 1000 bytes is not cut. Correct.
  - 2010 bytes keeps the last 1000 behind "…", and `ToValidUTF8` drops a split rune. Correct.
- `CheckRenameTooling`:
  - Cards with no symbol pair: returns nil and runs no check. Correct.
  - First symbol card with empty Tools: refuses with `ErrRenameToolMissing`. Correct.
  - Tools set, Checks empty: returns nil. Correct as coded; whether that is enough is the handler's call.
  - Nil `Run`: falls back to `RunRenameCheck`. Correct.
  - A failing check: wraps both sentinels and ends with a way forward. Correct.
  - The checks run once per call, not once per symbol card. Correct, since the checks are hub-wide.
- `renameToolRefusal`: adds `webster: batch NN-slug:` in front and ", then re-run `lym webster &lt;verb&gt; N`" at the end. The `rename_tool_missing` mapping in `webstercli` still matches through `errors.Is`. Correct.
- `BeginBatch`: a failing check returns before any state is written. A batch number the plan lacks skips the check and reaches the `findBatch` refusal. Correct.
- `recoverSpawn`: a failing check returns before the strand is prepared, and the prior record is unchanged. Correct.
- Weaver `runBatch`: a failing check returns an error after `beginBatch` has saved the begun partition, without setting `st.Stop`. A re-run keeps the begun batch through `PendingPartitionKeepingBegun` and runs the check again, so the batch stays retryable. Correct. The way the refusal is shown is wrong; see finding 1.
- `webstercli` `wireHub`: leaves `Run` nil, which falls back to the real runner. Standalone mode has empty Tools, so it keeps the old refusal. Correct.

**Findings**

1. **LOW, design.** Location: `internal/weaverengine/run.go:406`, with the cause in `internal/weaverengine/run.go:712-733`.
   - On the Weaver path, a failed check's output tail is cut from its end, so the decisive last lines are lost.
   - `CheckRenameTools` quotes the last 1000 bytes of the output (`renamecheck.go`, `outputTail`).
   - Weaver passes the refusal to `stopReason`. Its `truncateCause` keeps only the first 600 bytes (`stuckReasonBytes`) of the text before the way forward, through `clipBytes`, which returns `text[:cut] + "..."`.
   - Before the output starts, the text already carries two sentinel messages, the symbol pair, the card, the key, the command (`uv run --no-project --with rope python -c "import rope"`) and the worktree path: about 300 bytes. Only about 300 bytes of the output's head survive, and the actual error (the last traceback line or uv's resolution error) is dropped.
   - The Weaver test passes only because its scripted output is short (`run_test.go:102`).
2. **NIT, design.** Location: `internal/languageconfig/renamecheck.go:346-347`.
   - A check shell killed by a signal from outside, rather than by the timeout, is reported as "exited -1".
   - `verifyrun` returns `(exitErr.ExitCode(), nil)`, which is -1 for a signal (`internal/verifyrun/run.go:166-169`). `CheckRenameTools` formats it as an exit code instead of naming the signal.

Tool calls:
- `sed` of `internal/verifyrun/run.go:150-185` and `internal/weaverengine/run.go:690-740`. My context had `runTied` only up to `if err == nil`, and none of `stopReason`, `truncateCause` or `clipBytes`, which decide how the refusal is reported.

No throwaway repositories created.
