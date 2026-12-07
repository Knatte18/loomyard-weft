```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with concrete inputs.

**Per function / branch: case run, verdict**

- `cachedStatusLineCommand`, cache missing (`/nonexistent/x`), under dash, bash, bash --posix and busybox: the redirection error is silenced, the shell does not exit, and it `exec`s the fallback with the payload unread. Correct.
- `cachedStatusLineCommand`, a cache that stands an hour, with a payload that has no trailing newline: the drain loop consumes the payload and the line prints in all four shells. Correct.
- `cachedStatusLineCommand`, a due or non-numeric `due` (the "soon" row): `[` fails or errors to /dev/null and lym runs with the payload unread. Correct.
- `cachedStatusLineCommand`, an empty file, or a file holding the due line and no line: the second `read` fails at EOF and lym runs. Correct.
- `cachedStatusLineCommand`, `printf` fails because stdout is closed (run under dash, bash and busybox): the `||` fallback runs after the payload has been drained, so lym gets an empty stdin. Wrong path, finding F1.
- `statusLineCachePath` with an empty launch id: it resolves to the `statusline` directory, and reading a directory fails, so lym runs. Prepare always passes `cmp.Or(launchID, sessionID)`, which is never empty. Correct.
- `writeStatusLineCache` with due = now + 30 s: it writes `"&lt;unix&gt;\n&lt;line&gt;\n"` atomically through `fsx.AtomicWriteBytes`, which also `MkdirAll`s the directory, so the explicit `MkdirAll` duplicates that. Correct; the duplication is not a correctness issue.
- `writeStatusLineCache` failure inside `RecordStatusLine`: usage, ledger and sample are already written, then an error is returned and output.Err replaces the status line. Finding F2.
- `RecordStatusLine` on account `default`: it returns before any cache write, so that session runs lym on every refresh as before. Correct.
- `RecordStatusLine` with no launch (an older build's command): no cache is written. Correct.
- `RecordStatusLine` with an empty payload (the F1 fallback): `read=false`, so it writes no usage and no sample, stamps the ledger with activity and writes a cache of the account label alone. No record is corrupted. Correct.
- `recordLaunch` prune loop: deleting from a map while ranging over it is defined in Go. `removeStatusLineCache` runs inside the `updateCacheRecord` closure, so if the ledger write fails afterwards the cache files are gone while their entries stay. The only effect is that a stale launch runs lym. Correct.
- `removeStatusLineCache`, ENOENT (a launch from an older build has no cache): ignored. EACCES: logged and the file is left, but the ledger entry is deleted anyway, so nothing will ever retry the removal. Finding F3.
- Pruning, leftover files: a crash between `os.CreateTemp(dir, ".tmp-")` and the rename leaves a `.tmp-*` file in `statusline/` that pruning never removes. Folded into F3.
- `statusLineCommand` / `Prepare` / `OpenLaunch` / `OperatorLaunch`: the new `machineDir()` error path is not a new failure mode, since account resolution already reaches `machineDir` (`pickorder.go:307,331,350`). The `err` declared inside the `if lymErr == nil` block in `OpenLaunch` shadows harmlessly. Correct.
- Resume: Prepare keeps the same session or launch id and, per `claudeengine.go:187-189`, stays on the account the record names, so the cache line belongs to the same account. Any mismatch would be bounded by the 30 s span. Correct.
- `machineKeeperAt` / `workingLocation`, outside every hub (nil location): `dirs` is zero and `call.Hub` is empty, the same as the old `currentHubPath`. Correct.
- `statuslineCmd` with the stencil seed skip: `RecordStatusLine` reads `claude.yaml` through `loadAccountConfig` and no stencil. Correct as far as the code shows.
- `statusLineCacheSpan = sampleSpacing/2`, with the 60 s refresh: a timed run 60 s after the last lym run always finds the line due, so sampling holds once a minute. Correct.

**Findings**

1. **F1. LOW, design.** `internal/shuttleengine/claudeengine/statusline.go:67-69` (`cachedStatusLineCommand`).
   - When the builtin `printf` fails, the `|| exec` fallback runs lym after the payload has been drained, so lym sees an empty stdin. This contradicts the doc comment, which says lym runs "with the payload still unread", and the summary's claim that the command "never exits" early.
   - The cause is grouping the drain-and-print block on the `&amp;&amp;` chain's left side of `||`.
   - Evidence: shell runs this session under dash, bash and busybox printed `printf: I/O error` and then `LYM-RAN`.
   - Effect: an extra lym run that records a reading-less ledger stamp and cache, written to a stdout that is already broken. No data is corrupted.

2. **F2. LOW, design.** `internal/shuttleengine/claudeengine/accountverbs.go:384-386` (`RecordStatusLine`).
   - A failed cache write returns an error after usage, ledger and sample are already committed. The session then shows an error in place of a correctly recorded line, and every later refresh runs lym again.
   - The cache is an optimisation whose absence only falls back to the old behaviour. Failing the whole verb misreports a successful record, and returning the line with a logged warning would fit better.

3. **F3. LOW, design.** `internal/shuttleengine/claudeengine/statusline.go:98-102` with `sessionledger.go:147-151`.
   - When a removal fails, the file is logged and left, but the ledger entry is deleted in the same pass, so no later prune can find that file again.
   - A `.tmp-*` file left by an interrupted `fsx.AtomicWriteBytes` (`fsx.go:57`) in `statusline/` is likewise never removed.
   - Cache files can therefore outlive their launches with nothing to remove them. They are small, so this is low cost, but the directory grows without bound in those cases.

Tool calls:
- grep of `machineDir()` in `accountenv.go`/`pickorder.go` and of `fsx.AtomicWriteBytes`. The manifest did not show whether account resolution already reaches `machineDir`, nor how the atomic write names and places its temp file.

No throwaway repositories created.
