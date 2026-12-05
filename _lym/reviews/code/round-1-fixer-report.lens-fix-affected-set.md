```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: no findings. The fixes cover every member of each set I searched.

Set checks, one per finding:
- **F3 (t.Skip off Linux):** the diff against the merge base adds no other off-Linux `t.Skip`. The two remaining ones, `internal/slackengine/files_test.go:82` and `cmd/lym/crosscompile_test.go:47`, are not in this change.
- **F4 (`IsAreaHub` fail-closed):** every non-test caller reaches it through `hubregistry.areaOff` or `areacli.findAreaHub`. Both pass the new `true, nil` through. `Records.IsAreaHub` (`hubregistry.go:111`) returns `!off`, so `machinecli`, `creelcli` and `claudeengine` all get fail-closed with no error path left to rely on.
- **F9 and F15 (area-file-only wording):** a repo-wide search for "area file exists" wording finds `hubgeom/doc.go:25`, `areacli/doc.go:6`, `hubregistry/doc.go:17` and the `creelcli` comment. All four now name `area.enabled`.
- **F1 (degrading set):** `areaengine` is in both the test set and `PATTERN-config-layers.md:110`. No other pattern or doc lists the degrading callers.
- **F13 (daemon spawn refused):** `RefuseSpawnOutsideArea` has two non-test callers, `dobbygeom.go:190` and `creelcli/spawn.go:64`. Both propagate the new refusal as an error.

No throwaway repositories created.

Tool calls (3 of 6):
1. Grep for off-Linux `t.Skip` calls, area-file-only wording and degrading-list mentions. My context lacked the repo-wide results.
2. `git diff` of `internal/slackengine/files_test.go` against the merge base, to see whether the slackengine skip came from this change. It did not.
3. Read `hubregistry.go:100-135`, to confirm the `IsAreaHub` wrapper passes the fail-closed result through.
