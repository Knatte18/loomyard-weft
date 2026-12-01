```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: I reran the set searches for F1, F2, F5 and F19. Only F19 has a gap, and it is LOW.

**Findings**

1. LOW — F19, `internal/machinecli/hubs.go:82` and `internal/machinecli/cli.go:39,57,59`.
   - The fix reworded `recordDir`, `liveHubs`, `lookupHub`, the file header, and `liveHubGeometries`.
   - Twin comments still say "machine record": the `hubsToSweep` doc, and the `deps` field docs for `hubs`, `liveHubEntries` and `lookupHub` in `cli.go`.
   - The `cli.go:57` and `cli.go:59` field docs repeat the reworded sentences almost word for word.
   - The same stale phrase also sits in `machinecli/doc.go:61,112`, `slackcli/cli.go:340,345`, and `reedcli/retile.go:43,54` and `doc.go:38`. The review named none of these, so they are optional.

**Checked, no finding**

- **F1:** no `os.UserConfigDir` or area `configDirName` use is left in non-test code. The remaining hits belong to `configengine` and `desktoplauncher`, which are unrelated.
- **F2:**
  - No `TestHelperConnect` or `helperSocketEnv` remains.
  - Every `t.Skip`, `GOOS` early return and `runtime.GOOS` hit in the branch's changed test files already existed on main. None was added by the branch, so the fix covers every new instance.
  - Of those, `server_test.go:1221` is a skip for root and the rest are Windows- or Linux-bound branches.
- **F5:** `SlackGeometry` callers outside `liveHubGeometries` still call `SlackGeometry`, as the review asked. They are in `fabriccli/anchordeps.go`, `beamcli/dobbydeps.go`, `slackcli/wiring.go:114,345,365` and `orchcli/paths.go`.

**Left unchecked:** F3, F6, F7 and F8–F18, since none has a set premise.

**Tool calls (2 of 6)**
1. A combined grep and `git diff --name-only` for skips, helper leftovers, `os.UserConfigDir`, `SlackGeometry(` callers and "machine record" wording. My context lacked these repo-wide searches.
2. `git diff main...HEAD` filtered for added `t.Skip` or `GOOS` lines in test files. My context could not show whether any skip was newly added by the branch.
