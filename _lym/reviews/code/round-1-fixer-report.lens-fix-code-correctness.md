```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (lens fix-code-correctness).

**1. LOW: a read that skips KWin is reported as a recovery**
- **Changed text:** the early `return nil, nil` at the top of `RecordMovedHomes` (`internal/kwinplace/homeread.go`, F6).
- **Summary:** after a failed read, a later read that finds nothing placeable logs that windows "read again", though nothing was read, and ends the failure episode.
- **Evidence:** `WindowHomeReader.read` calls `r.failures.Recover("reedcli: where the hub's windows stand reads again", ...)` on any nil error.
- **Concrete case:** KWin queries fail, so the episode is open. During a machine start every entry is unsettled after `RecordOpen`, or every mode is off. The early return gives `nil, nil`, `Recover` runs, and the next failing read warns again. This breaks "A read that fails is logged once per episode".

**2. LOW: "seen back on its home" holds only for a tiled window**
- **Changed text:** the `RecordMovedHomes` doc line "A window seen back on its home is recorded as last seen there", and the same sentence in `_lym/landing/summary.md`.
- **Summary:** a window back on its home but untiled or minimized is not recorded, so a later hand move to the desktop it overflowed to is ignored.
- **Evidence:** `planMovedWindows` skips a minimized window, and `!tiled` hits `continue` before any home case reaches the write.
- **Concrete case:** home d2, `LastDesktop` d3 after an overflow. The operator drags the window to d2 and leaves it untiled, so `LastDesktop` stays d3. The operator later tiles it on d3, and `desktop == entry.LastDesktop && homeOf != ""` skips it.

**No other findings.**
- I traced the write closure (rehome, back-home and newer-window paths), `sessionWindow`, `sittingOn` with `renumber`, and the F3 `ctx.Err()` branch, and found no wrong result.
- The renamed `planMovedWindows` and the new `sessionWindow` signature have their callers updated.
- The parent's red-check run showed each added or changed test row failing with its code broken. The F6 early return has no test of its own.

Further tool calls: none.
