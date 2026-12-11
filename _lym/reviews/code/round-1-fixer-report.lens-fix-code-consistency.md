```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the committed fix change set.

Finding sets left unchecked: none. F1's set (`LastDesktop` writers) matches the parent's grep, `sessionWindow` has its one caller updated, and nothing outside the `homeread` files names the renamed `planMovedHomes`/`movedHome`.

1. **LOW**
   - **Changed text:** the F1 skip, against `internal/reedcli/homeread.go` on `read` and the intro of `_lym/landing/summary.md`.
   - **Summary:** two statements still give the unqualified rule that every window tiled off its home is rehomed.
   - **Evidence:** `read`'s doc says "read records the hub's windows that stand in a tile of another desktop than their home as homed there." The summary intro says "A window that stands in a tile of a desktop other than its home is recorded as homed there". `planMovedWindows` now skips a window with `desktop == entry.LastDesktop` and a live home, such as an overflowed one. `kwinplace/doc.go` and the summary's bullets got the exception; these two did not.

2. **LOW**
   - **Changed text:** the F6 early `return nil, nil` in `RecordMovedHomes`, against `WindowHomeReader.read`.
   - **Summary:** a read that skips KWin counts as a recovery.
   - **Evidence:** `read` calls `r.failures.Recover("reedcli: where the hub's windows stand reads again", ...)` on any nil error. After a failed read, if no placed window's mode places any more (all turned off, or entries unsettled after reopen), the next call logs that the windows read again although nothing was queried.

Tool calls:
- grep for the renamed and public home-read symbols: my context had no repo-wide search for them after the rename.
- Read `internal/kwinplace/doc.go` lines 20-63: my context held only line 68 onward, and the home and places rules sit above it. Nothing there disagrees with the change.
