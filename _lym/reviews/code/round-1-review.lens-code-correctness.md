```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness — list of each function/branch, the case run, and the verdict:

1. **`approveTenter` store path** — case: account home `/home/u`. Test computes `/home/u/.local/state/tenter/approved` and `MkdirAll`s `/home/u/.local/state/tenter`. Tenter (`internal/grants/protected.go:143-154`) uses `user.LookupId(Getuid).HomeDir` joined with `.local/state/tenter/approved`; `user.Current` reads the same passwd home. No link resolution on the store on either side. Correct.
2. **MkdirAll failure branch** — case: read-only home → Skip before the removal is registered and before anything is written. Correct (no entry left).
3. **`approvalEntryPath`** — case: ConfigDir `/tmp/x/_bolt/_tenter` where `/tmp` is a link. Test: `EvalSymlinks` → hex SHA-256. Tenter: `configdir.Find` sets `Path` = `EvalSymlinks(filepath.Clean(abs))` (configdir.go:107), `approval.Write` → `EntryPath(store, config.Path)` = hex SHA-256 (store.go:73-76). The approve line passes the same absolute `ConfigDir` via `TENTER_CONFIG_DIR`. Entry kind is a directory; `RemoveAll` handles it. Correct.
4. **EvalSymlinks error branch** — case: missing ConfigDir — unreachable, `MkdirAll(ConfigDir)` + `WriteFile` just ran. Correct.
5. **Cleanup on exit paths** — approval success: entry removed, correct. Landlock skip (typed `no`): tenter writes nothing, `RemoveAll` on missing path → nil, correct. "asked no confirmation" Fatalf: nothing written, correct. Failed exit code: `Write` failed midway; its build dir sits beside the store and is removed by its deferred `os.RemoveAll`, correct. Failed removal → `t.Errorf` naming the entry, correct.
6. **`awaitFile` timeout path after typing `yes`** — case: tenter is still inside `approval.Write` (waiting up to 10 s for the store lock, `lockWait`, exchange_linux.go:17) when the 60 s `smokePaneWindow` lapses. Fatalf → cleanup removes a not-yet-existing path; the approve process in the pane continues until the reed server goes down and may rename its entry in afterward, leaving it. Narrow (60 s window vs 10 s lock wait). Not correct in principle.
7. **Cleanup order** — LIFO: entry removal runs before the earlier-registered runproc kill and `pairReed.Down`. Tenter checks the approval only at a start, so already-running confined processes are unaffected; a host runner attempting a new start during teardown would be refused, but no assertion runs then. Correct.
8. **Removal reaching the right path** — case: future tenter naming drift. Nothing asserts `entry` exists after a 0-exit approval; `RemoveAll` on a missing path returns nil, so a drift silently reintroduces the per-run leftover — the defect the task exists to remove. With the pinned tenter the result is correct; a future break is undetected.

Findings:

- **MEDIUM, design** — `internal/creelcli/smoke_broker_test.go:243-249` (`approveTenter`): nothing shows the removed path is the entry the approval wrote. After the approve exit code reads 0 the test never stats `entry` (or `entry/entry.json`), and `os.RemoveAll` succeeds on a missing path, so a change in tenter's store location or entry naming silently restores the per-run leftover. Evidence: smoke_broker_test.go:246,265-267; tenter `internal/approval/store.go:73-76`. Fix: after the exit-code check at line 265, `os.Stat(entry)` and `t.Fatalf` naming `entry` when it is missing.
- **LOW, design** — `internal/creelcli/smoke_broker_test.go:265-266`: on the `awaitFile` timeout after `yes` is typed, the approve process can still be inside `approval.Write` when the cleanup has already removed the not-yet-written path, so the entry it renames in afterward survives. Evidence: tenter `cli/approve.go:89-95`, `internal/approval/exchange_linux.go:17` (`lockWait` 10 s), `smoke_helpers_test.go:33` (`smokePaneWindow` 60 s). Fix: on that failure path, type `C-c` into the approver pane (or wait for the pane's shell) before failing, or have the cleanup wait for the approve line's code file before removing.

No throwaway repositories created.

Tool calls:
1. Grep of `smoke_helpers_test.go` for the approver strand's cleanup / `smokePaneWindow`, and of tenter's `approval` package for `lockWait` — context lacked both timing windows needed for the timeout-path case.
