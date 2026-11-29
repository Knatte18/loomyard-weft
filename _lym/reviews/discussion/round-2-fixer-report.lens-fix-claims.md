```yaml
lens: fix-claims
outcome: reported
```

**Lens fix-claims:** I checked the claims the fix added to `_lym/discussion/decision-record.md` against HEAD.

Claims that hold:
- **Junction exclude:** `WireJunctionsWith` calls `seedGitExclude`, which writes an exclude pattern for each junction name (`internal/fabricengine/junction.go:666`). `internal/fabriccli/clone.go:114` says `.lym` is excluded this way.
- **lym's writes under the anchor's `.lym`:** reed's state is at `&lt;anchor&gt;/.lym` (`internal/reedengine/lifecycle.go:34`) and the shuttle run root is at `&lt;anchor&gt;/.lym/shuttle` (`internal/shuttleengine/rundir.go:73`). The queue's scratch directory is `LoomScratchDir` (`internal/loomcli/landingdeps.go:128`).
- **Report paths carry the row name:** `internal/landingshed/fixerrun.go:117` and `internal/landingshed/fixreview.go:194-195`.
- **The queue rows run under `NameFinalize`:** `internal/loomcli/finalize_queue_integration_test.go:245` and `:1850`.
- **FixCap terms:** the test-file, `testdata`, build-configuration, skip-marker and build-constraint checks match `internal/landingshed/fixcap.go:39-66`. A change that touches a test file is over the cap.

Findings:
- LOW: in D2, the sentence "That view leaves out `.lym/`, the `_lym` junction and the git directory, through the `.git/info/exclude` entries fabric's junction wiring … writes" credits the exclude file for leaving out the git directory. Git never lists its own git directory as untracked, so no exclude entry is involved. `seedGitExclude` writes patterns only for the junction names, from `WarpJunctions` over `names` (`internal/fabricengine/junction.go:47-57, 666-669`). The fix is to attribute only `.lym/` and `_lym` to the exclude entries and say that git's view never holds the git directory.

Tool calls:
- grep in `junction.go`, `fixerrun.go` and the queue test. My context lacked `WireJunctionsWith`'s exclude path, the fixer report's path and the queue's row name.
- grep for `WarpJunctions`, landingdeps' `ScratchDir`, reed's state dir and the shuttle run root. My context lacked where the excluded names come from and where lym writes under `.lym`.
