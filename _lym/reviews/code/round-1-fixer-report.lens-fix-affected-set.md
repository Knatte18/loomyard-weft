```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, rerunning the set searches behind F1, F2 and F3.

No findings.

- **F1:** the only stencils under `contracts/stencils/gatefix/` that forbid a `_lym` path are the darn and card bodies, and both now carry the exemption. The `Never commit a path under _lym` line stays, as the review asked. Plan and discussion bodies have no such ban.
- **F2:** `rowVisitDir` has one non-test caller, `gateFixerSeam` in `internal/loomcli/gatefixer.go`, and it passes the new argument. `internal/loomcli/wiring.go` is the only place that builds `gateFixerInputs`, and it sets `legacyRecordsDir`. The old `"gatefix"` literal appears only as `legacyGateFixerDirName` and `lymdirs.KeptGateFixerDirName`.
- **F3:** `keptRecordsAtTag` is the only non-test code that lists the kept directory through `FilesInDirAtRevision` and `SubdirsAtRevision`, and it now recurses. The other readers I found concern different directories, and `internal/reportengine/fixers.go` reads the gatefix tree by explicit depth.

I did not check F4 to F10. They are single-site changes, not sets.

Tool calls: 2 of 6. No throwaway repositories created.
- The first `Bash` call grepped the stencils, `rowVisitDir` callers and kept-directory readers. My context lacked the repo-wide caller and sibling-stencil sets. Its `scratchDir` pattern was too broad and the output was truncated.
- The second `Bash` call reran F2 and F3 with narrower patterns, because the first result was truncated.
