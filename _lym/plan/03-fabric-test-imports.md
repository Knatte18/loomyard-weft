# Card 3 — fabric-test-imports

**Create:**
- `plan:internal/fabricengine#RunsRootRelForTest` -> `func RunsRootRelForTest() string`
- `plan:internal/fabriccli_test#TestWorktreeSeam_CloneAndPullVerbs` -> `func TestWorktreeSeam_CloneAndPullVerbs(t *testing.T)`
- `plan:internal/testkit/fabrickit#WorktreeSeam` -> `type WorktreeSeam interface`
- `plan:internal/testkit/fabrickit#WorktreeSeamRecorder` -> `type WorktreeSeamRecorder struct`
- `plan:internal/testkit/fabrickit#RecordedWorktreeEvent` -> `type RecordedWorktreeEvent struct`
- `plan:internal/testkit/fabrickit#RequireOneWorktreeEvent` -> `func RequireOneWorktreeEvent(t testing.TB, seam *WorktreeSeamRecorder, dir, kind string) RecordedWorktreeEvent`
- `plan:internal/testkit/fabrickit#RequireCloneMadeWorktreeEvent` -> `func RequireCloneMadeWorktreeEvent(t testing.TB, seam *WorktreeSeamRecorder, dir string) RecordedWorktreeEvent`
- `plan:internal/testkit/fabrickit#RequireWorktreeSeamWarning` -> `func RequireWorktreeSeamWarning(t testing.TB, label, warning, worktree, heal string)`

**Extends:**
- `internal/testkit/fabrickit/doc.go`

**Edit:**
- `internal/fabricengine_test#cloneSingleRepo`
- `internal/fabricengine_test#requireOneRepositoryLayout`
- `internal/fabricengine_test#TestCloneHub_ShortnameRecordLifecycle`
- `internal/fabricengine_test#TestWorktreeSeam_Events`
- `internal/fabricengine_test#fakeWorktreeSeam`
- `internal/fabricengine_test#fakeWorktreeSeam.hear`
- `internal/fabricengine_test#fakeWorktreeSeam.failWithin`
- `internal/fabricengine_test#cloneHubResetRealHubCase`
- `internal/fabricengine_test#runRecordFiles`
- `internal/fabricengine_test#trackedUnderRoot`
- `internal/fabricengine_test#TestAdd_AtAnotherAnchorCommitsTheDeletionOfTheOnlyTrackedRunRecords`
- `internal/fabricengine_test#TestAdd_DropsParentRunRecords_SubpathAnchor`

**Delete:**
- `internal/fabricengine_test#fakeWorktreeSeam.onMadeDo`
- `internal/fabricengine_test#fakeWorktreeSeam.under`
- `internal/fabricengine_test#recordedEvent`
- `internal/fabricengine_test#requireOneEvent`
- `internal/fabricengine_test#requireCloneMadeEvent`
- `internal/fabricengine_test#requireWarning`

**Uses:**
- `internal/fabricengine#PushCloneBoard`
- `internal/fabricengine#AbandonSeededClone`
- `internal/fabricengine#InstallWorktreeSeam`
- `internal/fabriccli#CloneAndWire`
- `internal/heddleengine#Seam`
- `internal/fabricengine_test#TestCloneOneURL_JoinsTheNamespacedHub`

**Intent:** Make this concern's fabric tests import no package above fabric (D12), so `clone_singlerepo_integration_test.go`, `shortnamebinding_clone_integration_test.go`, `worktreeseam_integration_test.go`, `add_runrecords_integration_test.go` and `livestate_verbs_test.go` drop `internal/fabriccli`, `internal/hubreconcile` and `internal/shedrun`.
`grep -ln 'internal/\(fabriccli\|heddleengine\|hubreconcile\|shedrun\|shedengine\|boardengine\|vscode\|ideengine\|testkit/boardkit\|testkit/envkit\|testkit/takeoverkit\)"' internal/fabricengine/*_test.go`, with no file-name filter, finds:
- this concern's: those five and `hubworkspace_integration_test.go`, whose `vscode` import card 2 ends;
- `landing_integration_test.go` (`boardkit`'s replay install), the merge-and-landing concern of part 4;
- `spawn_status_integration_test.go` (`fabriccli`), which drives the CLI's add, a verb this part moves, but whose subject is the status pusher `SpawnStatusPush` starts, the push concern of part 2;
- `replay_integration_test.go` (`boardengine`) and `onerepository_lifecycle_integration_test.go` (`boardkit`'s replay install), the replay concern of part 5;
- `transitionplant_helper_test.go` (`shedengine` and `shedrun`), which plants run transitions for the code-tip and owner-guard push tests, part 2's concern.
Those five test other concerns' rules, so this card leaves them to part 7's test-import guard, which names what it admits.

**The single-repository clone tests** used `fabriccli.CloneAndWire` only to drive a clone; they assert `CloneHub`'s layout, the seed push and the abandon path, which are fabric's own verbs.
`cloneSingleRepo` drives them directly, as `CloneAndWire` orders them:
`fabricengine.CloneHub`, then `fabricengine.NewBolt(res.BoardDir).Commit`, which commits the binding and shortname records the clone wrote, then `fabricengine.PushCloneBoard`;
a failed commit returns through `fabricengine.AbandonSeededClone`, as `CloneAndWire` does.
It wires no junction and reconciles no config, which `CloneAndWire` adds above fabric.
`requireOneRepositoryLayout` drops its junction assertion: a hub `hubforge` built is wired by its fixture, and the helper's own rule is the records layout.
`TestCloneHub_ShortnameRecordLifecycle` runs its first clone as `CloneHub` then `Bolt.Commit`, ahead of its by-hand push.

**The live-state clone row.**
`cloneHubResetRealHubCase`'s `Run` calls `fabricengine.CloneHub` with the same `CloneOptions` in place of `fabriccli.CloneAndWire`, since its column is `CloneHub{Reset: true}` and its effect check reads only the board directory `CloneHub` makes;
its comment and the file comment at `livestate_verbs_test.go:58` say the hub is rebuilt through `CloneHub`, and the file drops `internal/fabriccli`.

**The worktree seam tests.**
The subtests of `TestWorktreeSeam_Events` that pin `internal/fabriccli`'s clone and pull verbs move to `internal/fabriccli`'s new `TestWorktreeSeam_CloneAndPullVerbs` (tier1, sequential, as the seam is process-wide), keeping their assertions:
"A failing seam never fails a clone, and its warning names the prime and reaches the result" (`:277`),
"A clone whose hub walk fails after a failed render carries the seam warning in its error" (`:294`),
"The clone verb prints seam_warning naming the render verb for a failing seam and empty for a healthy one" (`:325`)
and "A failing seam never fails a pull, and its warning reaches the result, the log, the verb's output and the hub pull's line" (`:424`).
The recording both packages' subtests need lives once, in `internal/testkit/fabrickit`, as `PATTERN-test-isolation` keeps shared support in one kit.
It is a wrapper that records each call and passes it on, which `PATTERN-test-stand-ins` counts as no stand-in, so the kit holds none, as its `doc.go` says:
`fabrickit.WorktreeSeam` is the kit's interface of the seam's two methods, `Made` and `TookIn` over `fabriclayout.WorktreeEvent`, which `heddleengine.Seam` and fabricengine's test seam satisfy without the kit importing either;
`WorktreeSeamRecorder` holds an inner `WorktreeSeam`, and on each call records the event with its checks, runs its made-event hook on a made event, passes the call to the inner seam and returns the inner seam's answer, with no refusal of its own;
it keeps today's `fakeWorktreeSeam`'s made-event hook and its events under a directory.
`RecordedWorktreeEvent` is today's `recordedEvent`: the kind, the event, whether the Bolt checkout existed, and the result of each check the recorder was handed.
Those checks are the recorder's field `Checks map[string]func(kind string, event fabriclayout.WorktreeEvent) bool`, each run when an event is heard, since the two checks today's `hear` makes read outside the kit's import set, the standard library, `internal/fabriclayout` and `internal/fabriccore`, which `TestEnforcement_FabrickitLeafOnly` holds:
the exclude-line check runs git through `internal/gitkit`, and the reconcile stamp check reads `internal/hubreconcile`.
`RequireOneWorktreeEvent`, `RequireCloneMadeWorktreeEvent` and `RequireWorktreeSeamWarning` are today's `requireOneEvent`, `requireCloneMadeEvent` and `requireWarning`, the last handed the heal verb's text the caller names.
In `internal/fabricengine`, whose tests D12 bars from importing `internal/heddleengine`, `fakeWorktreeSeam` stays as the recorder's inner seam, cut down to its refusal:
its `Made` and `TookIn` refuse an event under the directory `failWithin` names and answer nil otherwise, and `hear` keeps only that refusal.
`TestWorktreeSeam_Events` installs a `fabrickit.WorktreeSeamRecorder` over it, handed the exclude-line check, with `excludeLinesPresent` staying there, and calls the kit's helpers; `fakeWorktreeSeam`'s `onMadeDo` and `under`, `recordedEvent`, `requireOneEvent`, `requireCloneMadeEvent` and `requireWarning` go.
The reconcile stamp check and the `hubreconcile` import go too, and the file drops `internal/fabriccli`.
The one assertion that reads the stamp check, that the clone's made event fired before the hub walk (`worktreeseam_integration_test.go:223`, in the subtest at `:215` that stays), pins the order `CloneAndWire` runs in, so it moves, no looser, to `TestWorktreeSeam_CloneAndPullVerbs`, onto the made event of the healthy-seam clone the clone-verb subtest runs.
The moved subtests in `internal/fabriccli` install a `fabrickit.WorktreeSeamRecorder` over the real `heddleengine.Seam{}`, as `cmd/lym` installs it, handed only the reconcile stamp check, through `hubreconcile.Geometry`'s `StampPath`, the one check that stays on the `fabriccli` side.
`internal/fabriccli`'s test package may import `internal/heddleengine`, whose dependency closure holds no `internal/fabriccli`.
They provoke the seam's failure through heddle's state, never through the recorder:
`Renderer.Render` returns an error when it cannot read a file target's path, before it looks at the exclude list (`internal/heddleengine/render.go`), and both `Seam.Made` and `Seam.TookIn` return it.
For a failing-seam clone, the code origin it clones commits a file under `CLAUDE.local.md/`, so the cloned prime holds a directory at the claude-file target's path;
a healthy-seam clone, such as the clone-verb subtest's healthy row that carries the made-before-the-walk assertion, clones an origin with no such file.
For the pull subtest, the prime's `CLAUDE.local.md` is made a directory, any rendered file there removed first,
and the code origin commits a change to `AGENTS.md`, a re-render path of that target, in place of `moved.txt`, since `TookIn` renders only for a changed re-render path.
Unverified: that the clone and its wiring get past the tracked directory, and that each moved assertion still fails once the code it covers is broken.
`internal/testkit/fabrickit/doc.go` gains: it also records the events fabric's worktree seam hears, passing each to the seam it wraps, and asserts on them.

**The run-records tests** take the run-records root from the seam `internal/hubforge` installed, through `RunsRootRelForTest` in `export_test.go`, which returns the installed `RunRecordPaths.RunsRootRel()`.
`runRecordFiles`, `trackedUnderRoot` and both tests call it after building their hub, so the file drops `internal/shedrun` and the path stays shed's (D12: no hard-coded stand-in).

No assertion changes but the made-before-the-walk assertion's move, and no tier changes; the moved subtests keep tier1, and only how they make the seam fail changes.

The decision record's scope lists `internal/heddleengine`, `internal/hubreconcile` and `internal/shedrun` as receivers, and none gains a test here:
the subtests that drive a clone through `CloneAndWire` pin `internal/fabriccli`'s verbs, so they move there, as D12's first bullet asks;
the stamp check observes `internal/hubreconcile`'s state and pins none of its rules, which `internal/hubreconcile`'s `TestGeometry_Paths` already pins;
the run-records root is pinned by `internal/shedrun`'s `TestRunsRootRel`;
and `internal/heddleengine`'s `TestCloneAndWire_RendersThePrimeThroughTheHeddleSeam` already holds the render the clone tests reach.

**ImpactSummary:** five fabricengine test files lose their imports above fabric; four worktree-seam subtests move to a new fabriccli test file over heddle's real seam, a recording wrapper of the seam goes to `internal/testkit/fabrickit` for both packages, fabricengine's own test seam shrinks to its refusal, and one test export is added.

**Commit:** 3: fabric tests: drop the clone, seam and run-record tests' imports above fabric
