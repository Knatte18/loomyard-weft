```yaml
lens: fix-consistency
outcome: reported
```

Findings of the fix-consistency lens: no BLOCKING or MEDIUM findings; one LOW.

**LOW — `docs/gate-farm.md:44-45, 83-86` (twin of the changed step 4 of `farmSetupScript`).**
- Step 4 now drops a RAM-root tmpfs the root server mounted without the farm user's `uid=` option, and mounts the fstab one in its place.
- The docs still say only "mounts the RAM root for that user" (line 85) and "stops a farm server still running as root … hands its install directory to the farm user" (line 45).
- Neither mentions that the old mount and what it held (kept trees, builds, caches) are dropped, so the runs it held and the stores are cleared.
- A reader moving a root-paired farm would notice the cut cache and trees.
- Evidence: the new line `if mountpoint -q {ramroot} && ! findmnt ... uid=...; then umount -l {ramroot}; fi` against the doc text above.

What I checked and found consistent:
- `internal/farmserve/doc.go:244-247` already says only the test-only mode keeps a hard limit below 1, matching the `LimitCoreDumps(opts.StandIns)` change.
- `internal/farmserve/doc.go:184-186` and `docs/gate-farm.md:176-177` already say the server installs no package.
- `internal/langtable/langtable.go:211` carries the wording the other four sites now match.
- No code or doc outside the change set references `ServerFileMasks` or `ProbeNotRoot`, and the only `farmserve.Probes` literal is `DefaultProbes`.

Throwaway repositories created: none.

Tool calls (3 of 6):
1. `grep` over the repository for stale core-limit, package-install, `ServerFileMasks` and `ProbeNotRoot` wording; my context lacked the repository-wide twin sites.
2. `grep` over `docs/gate-farm.md`, `pattern/PATTERN-gate-farm.md`, `internal/farmserve/doc.go`, `internal/gatecli` for the same wording and migration text; my context lacked those files.
3. `sed` of `docs/gate-farm.md` lines 75-92 and `internal/farmserve/doc.go` lines 240-250; my context lacked the migration steps and the runner doc.
