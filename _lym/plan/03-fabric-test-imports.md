# Card 3 — fabric-test-imports

**Create:**
- `plan:internal/fabricengine#RunsRootRelForTest` -> `func RunsRootRelForTest() string`
- `plan:internal/fabriccli_test#TestWorktreeSeam_CloneAndPullVerbs` -> `func TestWorktreeSeam_CloneAndPullVerbs(t *testing.T)`
- `plan:internal/fabriccli_test#recordingWorktreeSeam` -> `type recordingWorktreeSeam struct`
- `plan:internal/fabriccli_test#recordedSeamEvent` -> `type recordedSeamEvent struct`
- `plan:internal/fabriccli_test#requireOneSeamEvent` -> `func requireOneSeamEvent(t *testing.T, seam *recordingWorktreeSeam, dir, kind string) recordedSeamEvent`
- `plan:internal/fabriccli_test#requireCloneMadeSeamEvent` -> `func requireCloneMadeSeamEvent(t *testing.T, seam *recordingWorktreeSeam, dir string) recordedSeamEvent`
- `plan:internal/fabriccli_test#requireSeamWarning` -> `func requireSeamWarning(t *testing.T, label, warning, worktree string)`
- `plan:internal/fabriccli_test#seamExcludeLinesPresent` -> `func seamExcludeLinesPresent(t *testing.T, event fabriclayout.WorktreeEvent) bool`

**Edit:**
- `internal/fabricengine_test#cloneSingleRepo`
- `internal/fabricengine_test#requireOneRepositoryLayout`
- `internal/fabricengine_test#TestCloneHub_ShortnameRecordLifecycle`
- `internal/fabricengine_test#TestWorktreeSeam_Events`
- `internal/fabricengine_test#fakeWorktreeSeam.hear`
- `internal/fabricengine_test#runRecordFiles`
- `internal/fabricengine_test#trackedUnderRoot`
- `internal/fabricengine_test#TestAdd_AtAnotherAnchorCommitsTheDeletionOfTheOnlyTrackedRunRecords`
- `internal/fabricengine_test#TestAdd_DropsParentRunRecords_SubpathAnchor`

**Uses:**
- `internal/fabricengine#PushCloneBoard`
- `internal/fabricengine#AbandonSeededClone`
- `internal/fabricengine#InstallWorktreeSeam`
- `internal/fabriccli#CloneAndWire`
- `internal/fabricengine_test#TestCloneOneURL_JoinsTheNamespacedHub`

**Intent:** Make this concern's fabric tests import no package above fabric (D12), so `clone_singlerepo_integration_test.go`, `shortnamebinding_clone_integration_test.go`, `worktreeseam_integration_test.go` and `add_runrecords_integration_test.go` drop `internal/fabriccli`, `internal/hubreconcile` and `internal/shedrun`.
`grep -ln 'internal/\(fabriccli\|heddleengine\|hubreconcile\|shedrun\|shedengine\|boardengine\|vscode\|ideengine\|testkit/boardkit\|testkit/envkit\|testkit/takeoverkit\)"' internal/fabricengine/*_test.go`, filtered to this concern's file names, finds those four and `hubworkspace_integration_test.go`, whose `vscode` import card 2 ends.

**The single-repository clone tests** used `fabriccli.CloneAndWire` only to drive a clone; they assert `CloneHub`'s layout, the seed push and the abandon path, which are fabric's own verbs.
`cloneSingleRepo` drives them directly, as `CloneAndWire` orders them:
`fabricengine.CloneHub`, then `fabricengine.NewBolt(res.BoardDir).Commit`, which commits the binding and shortname records the clone wrote, then `fabricengine.PushCloneBoard`;
a failed commit returns through `fabricengine.AbandonSeededClone`, as `CloneAndWire` does.
It wires no junction and reconciles no config, which `CloneAndWire` adds above fabric.
`requireOneRepositoryLayout` drops its junction assertion: a hub `hubforge` built is wired by its fixture, and the helper's own rule is the records layout.
`TestCloneHub_ShortnameRecordLifecycle` runs its first clone as `CloneHub` then `Bolt.Commit`, ahead of its by-hand push.

**The worktree seam tests.**
The subtests of `TestWorktreeSeam_Events` that pin `internal/fabriccli`'s clone and pull verbs move to `internal/fabriccli`'s new `TestWorktreeSeam_CloneAndPullVerbs` (tier1, sequential, as the seam is process-wide), keeping their assertions:
"A failing seam never fails a clone, and its warning names the prime and reaches the result" (`:277`),
"A clone whose hub walk fails after a failed render carries the seam warning in its error" (`:294`),
"The clone verb prints seam_warning naming the render verb for a failing seam and empty for a healthy one" (`:325`)
and "A failing seam never fails a pull, and its warning reaches the result, the log, the verb's output and the hub pull's line" (`:424`).
`recordingWorktreeSeam` is the copy of `fakeWorktreeSeam` they need, keeping the check that the reconcile stamp is absent when the made event fires, through `hubreconcile.Geometry`'s `StampPath`.
`recordedSeamEvent`, `requireOneSeamEvent`, `requireCloneMadeSeamEvent`, `requireSeamWarning` and `seamExcludeLinesPresent` are the copies of `recordedEvent`, `requireOneEvent`, `requireCloneMadeEvent`, `requireWarning` and `excludeLinesPresent` the moved subtests call, since a `fabriccli` test cannot import another package's test helpers.
In `internal/fabricengine`, `fakeWorktreeSeam.hear` drops that stamp check and the `hubreconcile` import, since no subtest left there clones through `CloneAndWire`, and the file drops `internal/fabriccli`.

**The run-records tests** take the run-records root from the seam `internal/hubforge` installed, through `RunsRootRelForTest` in `export_test.go`, which returns the installed `RunRecordPaths.RunsRootRel()`.
`runRecordFiles`, `trackedUnderRoot` and both tests call it after building their hub, so the file drops `internal/shedrun` and the path stays shed's (D12: no hard-coded stand-in).

No assertion changes and no tier changes; the moved subtests keep tier1.

The decision record's scope lists `internal/heddleengine`, `internal/hubreconcile` and `internal/shedrun` as receivers, and none gains a test here:
the subtests that drive a clone through `CloneAndWire` pin `internal/fabriccli`'s verbs, so they move there, as D12's first bullet asks;
the stamp check observes `internal/hubreconcile`'s state and pins none of its rules, which `internal/hubreconcile`'s `TestGeometry_Paths` already pins;
the run-records root is pinned by `internal/shedrun`'s `TestRunsRootRel`;
and `internal/heddleengine`'s `TestCloneAndWire_RendersThePrimeThroughTheHeddleSeam` already holds the render the clone tests reach.

**ImpactSummary:** four fabricengine test files lose their imports above fabric; four worktree-seam subtests and a seam copy move to a new fabriccli test file, and one test export is added.

**Commit:** 3: fabric tests: drop the clone, seam and run-record tests' imports above fabric
