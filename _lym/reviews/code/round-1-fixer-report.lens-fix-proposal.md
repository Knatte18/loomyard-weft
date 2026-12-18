```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal check of the changes for F1, F2 and F3.

**F3, LOW: `IsZombie` has no Windows declaration, unlike every other export in `internal/proc`.**
- **Changed text:** `internal/proc/proc_linux.go`, the new `IsZombie` (commit `fc864e249`). The review proposed that "a Linux-only declaration suffices".
- **What breaks:** `internal/proc/doc.go` opens "Package proc provides cross-OS primitives" and says how each Linux-only reader or signal behaves on Windows.
- **Evidence:** a loop over the top-level exported functions of `*_linux.go`, looking for a Windows, `_other` or shared counterpart, reports `IsZombie` as the only Linux-only one.
- **Effect:** a portable caller of `proc.IsZombie` would fail to compile on Windows. `IsRunning`, its sibling, is declared in both `proc_linux.go` and `proc_windows.go`. The two current callers are Linux-only files, so nothing fails today.
- **Docs:** `doc.go`'s liveness paragraph ("IsAlive reports… IsRunning reports…") also does not mention `IsZombie`.

No findings on the F1 or F2 proposals. In F2, `Report` stops reaping just before it prints the line, so "before the cost line is printed" is off only by that instant, which I do not count as a finding.

I created no throwaway repositories.

Tool calls:
1. Read `Start` and `Report` in `costkit.go`, plus `internal/proc/doc.go` and the `IsZombie`/`IsRunning` declarations. My context held only the first 45 lines of `costkit.go` and none of `doc.go`.
2. Compared the exported functions of `internal/proc` across platform files. My context listed the file names but not the Windows declarations.
