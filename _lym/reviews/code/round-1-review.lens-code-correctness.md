```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens, tracing each function and branch the diff adds or changes with concrete inputs.

**Functions and branches, the case run, verdict**
- `autonomySetCmd` RunE, unknown button arg `"halts"`: the map lookup misses, so `err` is the pre-built "no autonomy button" error, `hubPath` stays empty, no refresh is requested, and the bar shows the error. Correct.
- RunE, known button with `lymcwd.Getwd` failing: the error is shown and no refresh is requested. Correct.
- RunE, known button with `setAutonomy` failing after it has resolved `hubPath`: the refresh is requested and the error message replaces the "is now" message. Correct.
- RunE, known button on the write-nothing path: `setAutonomy` returns the name, the hub path and nil. The message "… of b is now halts" is true. Correct.
- `setAutonomy` with `dir` outside any worktree: returns `"", "", err` and the way forward names the buttons. Correct.
- `setAutonomy` skip check, effective level inherited from the parent chain and equal to the click: nothing is written and the beam keeps inheriting. The level the orch reads is the clicked one, so the message is true. Correct.
- Skip check, a local override equal to the click while the committed value differs: nothing is written and the message is true, since the orch reads that level. Correct.
- Skip check, a local override that differs from the click: the write runs, the read-back still sees the override, and the error names the way forward to unset it. Correct.
- Skip check, legacy value `true` read as halts, click halts: skipped. Correct.
- Skip check, refused (`ErrInvalid`) or unreadable setting: `read` is false, so the write runs. `autonomyReadFailed` logs through the deduplicating `autonomyFailures.Fail` (`internal/hubgeom/autonomy.go:107`) before the write, then the read-back decides the outcome. Correct.
- `setAutonomy` lock directory and lock acquire failures: each returns `"", hubPath, err`, and `defer` releases the lock on the skip path too. Correct.
- `autonomyButtonLevels` with an empty string or `"autonomy"`: lookup misses. Correct.
- `autonomyButtonCondition` `#{m:autonomy-*,#{mouse_status_range}}`: the other range names are shell, window, session, follow, slack, away, rc and `lymbtn*`, and none starts with `autonomy-`. Correct.
- `composeAutonomyClickCommand` word `#{q:mouse_status_range}`: it is left unpinned, so the `#{E:…}` expansion fills it. Range values are only `[a-z-]`, so the quoting is the same on sh and pwsh. It works the same way as the existing slack line (`panebin.go:245`). Correct.
- `autonomyButtonsFormat` inside `#{?cond,…,}`: every comma in the true branch sits inside a nested `#{…}`, and the `#[…]` styles hold no comma, so the conditional splits correctly. `autonomy-halts` is 14 bytes, inside tmux's 15-byte limit for a user range name. Correct.
- `statusFormatPinArgvs` over 4 formats: indexes 0–3 come in order, then style and interval, with the capacity computed. Correct.
- `pinGeometryOptionsLocked` status count: `strconv.Itoa(len(statusFormats))` gives `"4"`. Correct.
- `repinStaleBindingsLocked` after a newer build re-pins a server whose sessions an older build pinned: the global `status-format[0..3]` and the bindings are re-pinned, but each session's `status` stays `3`. Wrong; see F1.
- An older build's boot or attach on a server a newer build pinned: `pinGeometryOptionsLocked` pins `status-format[0..2]` and `status 3` unconditionally on its target. It leaves the global `status-format[3]` behind, and other sessions keep `status 4`. Inconsistent; see F2.
- `bindingsFixture.click` y coordinate: `30 - 3 + row`, so row 3 gives 30, the last row, as the old formula `30 - 2 + 2` did. Correct.
- `autonomyStateLine` and `autonomyButtonWords`: renames only, behaviour unchanged. Correct.

**Findings**

F1. Severity BLOCKING, class `design`. Location: `internal/reedengine/bindings.go:250` (`repinStaleBindingsLocked`), with `internal/reedengine/windowsize.go:139`.
Summary: the stale-build re-pin rewrites the four global `status-format` lines but never sessions' per-session `status` count. After an upgrade, the first reed op of the new build moves the action row to `status-format[3]`. Every session that an older build pinned to `status 3` then draws only lines 1–3, so its action row (HALT and the other configured buttons) disappears. It stays gone until that session is booted or attached again by the new build. A `switch-client` from line 2 runs no pre-flight.
Evidence: `bindings.go:263-268` loops over `statusFormatPinArgvs()` and then calls `pinBindingsLocked()`, with no `status` pin. The `status` count is pinned only in `pinGeometryOptionsLocked` on its one `target` (`windowsize.go:139`), and that runs from `lifecycle.go:636` and `attach.go:100` alone. `lock.go:256` runs the re-pin on every op.
Fix: have the re-pin also set `status` to `len(statusFormats)` on every reed session of the server, or pin the count where it cannot drift from the global formats.

F2. Severity LOW, class `design`. Location: `internal/reedengine/windowsize.go:96-109` (`statusFormatPinArgvs`).
Summary: an older build that boots or attaches on a server this build pinned overwrites `status-format[0..2]` and leaves the newer `status-format[3]` in place. A session still at `status 4` then draws the action row twice: in the old line 3 and in the leftover line 4. The newer build's next op re-pins the formats (the stamp is older, so it is stale) but does not undo `status 3` on the older build's session, which compounds F1.
Evidence: `pinGeometryOptionsLocked` pins formats unconditionally (`windowsize.go:129`). `bindingsStale` guards only the re-pin path (`bindings.go:91-108`).

Tool calls:
1. `grep` of `autonomyReadFailed` in `internal/hubgeom/autonomy.go` and `autonomyName` in `internal/beamcli/keynames.go`: to check what a failed pre-read logs and what the message prefix is. My context had neither body.

No throwaway repositories created.
