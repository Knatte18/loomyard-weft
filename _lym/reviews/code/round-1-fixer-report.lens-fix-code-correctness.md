Lens fix-code-correctness: I traced the changed code in `lymtemp` and `shuttleengine` (F1, F4, F5, F6) for correctness, callers and test strength.

**Findings**

1. **LOW**: `internal/shuttleengine/open.go`, the new `os.MkdirAll(sessionDir, 0o755)` before `r.launchWithTenter(...)`.
   - If `launchWithTenter` fails, `Open` returns without removing the directory it just made. The `AddStrand` failure path does remove it.
   - It leaves an empty directory under `shuttle-open`. `findOpenSession` skips a directory with no record, and `OpenLaunch` could already leave files there on the same path, so the harm is small.
   - With the tenting switch off, `launchWithTenter` ignores the directory, but `Open` now always creates it. Previously only `saveOpenRecord` created it.

**Checked, no defect**

- **`SessionDir` and its callers:**
  - `strandSessionOwner` returns a run directory found through a run record, an opened-session directory found through its record, or the worktree root. Each exists, so a revival cannot hit the new missing-owner refusal.
  - The other owners (`lymtemp.Dir()` and the worktree root) exist too.
  - The gate passed for `lymtemp`, `tenting` and `shuttleengine`.
- **`writeSessionOwner`:** the owner file is placed by rename, so a read never sees a partial file.
  - A read failure other than not-exist now errors, with context.
  - A mismatched owner errors, naming both owners.
- **`Sweep` with `deadRuns`:**
  - The map is filled only after a run directory was removed in an applied sweep, or listed in a dry run. A failed removal never enters it.
  - `r…` entries sort before `s…`, so every run directory is judged first.
  - A dry run and an applied sweep list the same candidates. In an applied sweep the session directory's owner is gone from disk. In a dry run it is in `deadRuns`.
- **`orphanOwnerFile`:**
  - A `s….owner` file whose directory was just removed in the same applied pass vanishes with it, so its later `Lstat` returns not-exist and it is not listed twice.
  - In a dry run the sibling directory still exists, so the file is not listed.
  - `SessionDir` creates the directory before it writes the owner temp file, so an in-flight temp file is not mistaken for an orphan.
- **Tests:** the fixer's red-checks show each added assertion fails with its code broken. These were the missing owner, the collision, the orphans, the dead-run owner and the dry-run listing.

**Tool calls (1 of 6)**
- Read `internal/shuttleengine/tenter.go` lines 290–349 to check `strandSessionOwner`'s owners against the new missing-owner refusal. The context showed only grep hits for it.

No throwaway repositories created.
