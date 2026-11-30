# Card 2 — workspace-builder-seam

**Create:**
- `plan:internal/fabriclayout#WorkspaceFile` -> `type WorkspaceFile struct`
- `plan:internal/fabriclayout#BeamWorkspaceMark` -> `const BeamWorkspaceMark = "lym.generated"`
- `plan:internal/fabricengine#WorkspaceBuilder` -> `type WorkspaceBuilder struct`
- `plan:internal/fabricengine#installedWorkspaceBuilder` -> `var installedWorkspaceBuilder atomic.Pointer[WorkspaceBuilder]`
- `plan:internal/fabricengine#SetWorkspaceBuilder` -> `func SetWorkspaceBuilder(builder *WorkspaceBuilder) (restore func())`
- `plan:internal/fabricengine#hubWorkspaceFiles` -> `func hubWorkspaceFiles(l *lymcwd.Location, prime string, layout fabriccore.HubWorkspaceLayout) ([]fabriclayout.WorkspaceFile, error)`
- `plan:internal/fabricengine#HubWorkspaceFilesForTest` -> `func HubWorkspaceFilesForTest(l *lymcwd.Location) ([]fabriclayout.WorkspaceFile, error)`
- `plan:internal/fabricengine_test#installEchoWorkspaceBuilder` -> `func installEchoWorkspaceBuilder(t *testing.T)`
- `plan:internal/ideengine#BuildWorkspaceFile` -> `func BuildWorkspaceFile(file fabriclayout.WorkspaceFile) ([]byte, error)`
- `plan:internal/ideengine#Workspace` -> `var Workspace fabricengine.WorkspaceBuilder`
- `plan:internal/ideengine#TestBuildWorkspaceFile` -> `func TestBuildWorkspaceFile(t *testing.T)`
- `plan:internal/ideengine#TestBuildWorkspaceFile_WarnsAboutRelativeSettingKeys` -> `func TestBuildWorkspaceFile_WarnsAboutRelativeSettingKeys(t *testing.T)`
- `plan:internal/fabricengine_test#TestHubWork_CountsTheBuildersWrittenPathsAsLyms` -> `func TestHubWork_CountsTheBuildersWrittenPathsAsLyms(t *testing.T)`

**Edit:**
- `internal/fabricengine#RegenerateHubWorkspace`
- `internal/fabricengine#regenerateHubWorkspace`
- `internal/fabricengine#markBeamWorkspace`
- `internal/fabricengine#carriesBeamMark`
- `internal/fabricengine#lymWrittenInPrime`
- `internal/fabricengine#removeStaleBeamWorkspaces`
- `internal/fabricengine/doc.go`
- `cmd/lym#newRoot`
- `cmd/lym#TestPersistentPreRunE_InstallsSeams`
- `internal/fabricengine_test#TestRegenerateHubWorkspace`
- `internal/fabricengine_test#readWorkspaceFolders`
- `internal/fabricengine_test#regenerateHub`
- `internal/fabricengine_test#TestVerbsRegenerateHubWorkspace`
- `internal/fabricengine_test#assertFoldersAndNoPortals`
- `internal/fabricengine_test#TestAnchorChange`
- `internal/fabricengine_test#TestRemove_Snapshot`
- `internal/fabricengine_test#TestRemoveLocal`
- `internal/fabricengine_test#leaveLymsIgnoredFiles`
- `internal/ideengine#checkPrimeWritesHubWorkspace`
- `internal/ideengine#checkBeamOpensBeamWorkspace`
- `internal/ideengine#checkPrimeSeedWritesHubWorkspace`
- `internal/ideengine#checkPrimeSplicesSettingsAndRegenerates`
- `internal/beamcli#TestTearDownLeftovers_RemovesALandedAndACancelledPairAndTheirWorkspaceFolders`
- `internal/boardengine_test#TestReconcileOrigin_EndedRuns`

**Delete:**
- `internal/fabricengine#WorkspaceContent`
- `internal/fabricengine#installedWorkspaceContent`
- `internal/fabricengine#InstallWorkspaceContent`
- `internal/fabricengine#workspaceMembers`
- `internal/fabricengine#beamWorkspaceSettings`
- `internal/fabricengine#beamWorkspaceMark`
- `internal/ideengine#WorkspaceContent`
- `internal/ideengine/workspacecontent_test.go`
- `internal/fabricengine_test#readWorkspaceMembers`
- `internal/fabricengine_test#writeSettingsAt`
- `internal/fabricengine_test#workspaceSettings`

**Uses:**
- `internal/fabriclayout/doc.go`
- `internal/fabricengine#workspaceWindowTitle`
- `internal/fabricengine#lockHubWorkspace`
- `internal/fabricengine#writeHubWorkspace`
- `internal/fabricengine#RegenerateHubWorkspaceWithinForTest`
- `internal/fabricengine#SetHubWorkspaceBeforeLockHookForTest`
- `internal/fabricengine#SetAddFailAfterWarpHookForTest`
- `internal/ideengine#TestSpawnScenario`

**Intent:** Cut `internal/vscode` out of `internal/fabricengine` with the workspace builder seam (D13), the one optional seam this cut adds.
`hubworkspace.go` and `clone.go` hold fabricengine's only `internal/vscode` uses (`grep -rn internal/vscode internal/fabricengine --include=*.go` finds those two non-test files and `hubworkspace_integration_test.go`), and this card ends all three.

**The seam.**
`fabriclayout.WorkspaceFile` is one workspace file as fabric describes it: `Beam string` (`""` for the hub's own file), `Folders []WorkspaceFolder`, `Title string` (today's `workspaceWindowTitle`, which stays fabric's), `Anchor string` (the absolute anchor path of the file's worktree, `""` for a beam whose anchor cannot be read) and `PrimeAnchor string` (the prime's absolute anchor path).
`fabriclayout.BeamWorkspaceMark` replaces the unexported `beamWorkspaceMark`, so the IDE module refuses the mark by fabric's own name; `removeStaleBeamWorkspaces`' doc comment names it.
`fabricengine.WorkspaceBuilder` is a struct of `Build func(file fabriclayout.WorkspaceFile) ([]byte, error)`, which returns one file's bytes, and `Written []string`, the anchor-relative slash paths the IDE module writes in a worktree and git ignores.
`SetWorkspaceBuilder` stores the builder for the process through `installedWorkspaceBuilder`, accepts nil, and returns a restore of the value before, as the required seams' setters do.
`InstallWorkspaceContent`, its hook type and `workspaceMembers` go: the builder adds the members itself.
`InstallPairFolderNamer` stays, since folder names are fabric's vocabulary.

**The regeneration.**
`regenerateHubWorkspace` keeps its order: the prime and its anchor are resolved, the namer's names are read before the lock, the lock is taken when the board is present, and card 1's layout is read under it.
`hubWorkspaceFiles` then describes the hub file and one file per beam in layout order, with today's beam anchor read: a beam whose anchor cannot be read is logged as today and gets an empty `Anchor`.
With no builder installed the regeneration stops there, returning the hub file's path and writing and removing no workspace file; no fabric rule reads the file, so fabric's own state stays right (D13).
With a builder, every file is built before any is written, as today: a `Build` error is returned wrapped `build workspace: %w` for the hub file and `build workspace of beam %s: %w` for a beam's, and nothing is written.
Each beam file's bytes are marked with `markBeamWorkspace`, the hub file and the beam files are written through `writeHubWorkspace` only when their bytes change, a write is recorded as today, and `removeStaleBeamWorkspaces` runs last.
So a builder that fails is a regeneration failure, which `regenerateAfterVerb` and the direct callers handle as today.
`HubWorkspaceFilesForTest`, in `export_test.go`, runs the same prime read, lock and layout read and returns the files it would hand the builder, building none.

`lymWrittenInPrime` takes the editor paths from the installed builder's `Written`, joined under the prime's anchor as today, in place of its two `vscode` constants; with no builder it lists none, so a process without the builder names those files as work (D5 binds only a process with every seam).
`leaveLymsIgnoredFiles`, the fixture of `TestCloneOneURL_JoinsTheNamespacedHub`'s no-work cases, stops writing `.vscode/settings.json` and `.vscode/tasks.json`: in fabricengine's test binary no builder names them lym's, and the fixture keeps the other files lym writes whatever is installed.
`TestHubWork_CountsTheBuildersWrittenPathsAsLyms` (tier1, sequential, building its hub first) holds both branches: with `installEchoWorkspaceBuilder`, whose `Written` is the one fabric-test path `echoWritten`, an ignored file at that path under the prime's anchor is no work a `--reset` clone would lose; with the builder unset through `SetWorkspaceBuilder(nil)`, the same file is named as work.

**The IDE module.**
`ideengine.BuildWorkspaceFile` is today's IDE half, moved:
it reads the settings of `file.Anchor` with `vscode.ReadSettings`, and for a beam whose own settings are absent or unreadable (the latter logged as today) or whose `Anchor` is empty, the settings of `file.PrimeAnchor`;
an unreadable prime settings file is its error, `read prime settings: %w`;
for the hub file it logs today's warning when `vscode.RelativeSettingKeys` finds relative keys;
it splices the look with `vscode.WorkspaceSettings(settings, file.Title)`;
its members are today's `WorkspaceContent` member, the "tasks" member from `vscode.WorkspaceTasks` run in `file.Anchor`, or none when `Anchor` is empty;
it refuses a member named `fabriclayout.BeamWorkspaceMark`, a fail-loud wiring guard no input reaches, since its one member is "tasks";
and it returns `vscode.BuildWorkspace(file.Folders as vscode folders, settings, members)`.
`ideengine.Workspace` is `{Build: BuildWorkspaceFile, Written: [.vscode/settings.json, .vscode/tasks.json]}`, spelled from `vscode.ConfigDirName`, `vscode.SettingsFileName` and `vscode.TasksFileName`.
`ideengine.WorkspaceContent` goes with the hook; `cmd/lym/main.go` was its only caller.
Nothing in `internal/ideengine` spells a bare side token, which the vocabulary scan refuses outside fabric's owner set.

`cmd/lym#newRoot` installs `fabricengine.SetWorkspaceBuilder(&ideengine.Workspace)` in place of `InstallWorkspaceContent`, beside `InstallPairFolderNamer`, and `TestPersistentPreRunE_InstallsSeams` wants `fabricengine.SetWorkspaceBuilder` in place of `fabricengine.InstallWorkspaceContent`.
`internal/fabricengine/doc.go`'s sentence naming `InstallWorkspaceContent` and `PairFolderNamer` names `SetWorkspaceBuilder` and `PairFolderNamer`, and says a regeneration with no builder writes no workspace file.

**Tests in fabric.**
A test that reads only what fabric hands the builder asks `HubWorkspaceFilesForTest` and installs nothing, so it stays parallel: `TestAnchorChange`'s subtest at `anchorchange_integration_test.go:237` and `readWorkspaceFolders`, which the folder subtests of `TestRegenerateHubWorkspace` and `assertFoldersAndNoPortals` use.
A test that asserts what a regeneration wrote, removed or recorded installs `installEchoWorkspaceBuilder`.
That helper installs, through `SetWorkspaceBuilder` with the restore on `t.Cleanup`, a builder whose `Build` returns the file's `fabriclayout.WorkspaceFile` encoded as JSON and whose `Written` is `echoWritten`, one fabric-test path:
those bytes and that path are fabric's own request and test values handed back, no other module's output, so the test feeds fabric no stand-in for the IDE module (D12, D13).
`TestRegenerateHubWorkspace` and `TestVerbsRegenerateHubWorkspace` each call it first and drop their own `t.Parallel`, under D13's sequential rule; their parallel subtests stay parallel inside them.
`TestRegenerateHubWorkspace` loses the subtests whose rule moves to the IDE module: `CarriesNoTasksKeyWithNoHookInstalled`, `HandsTheHookTheBeamSlugAndAnchorOfEachFile`, `RefusesAHookMemberOfABeamFileAndWritesNoFile`, `WarnsAboutRelativeSettingKeys`, `SplicesTheBeamsOwnSettingsIntoItsFileAndThePrimesWhenItHasNone` and `FailsOnUnreadablePrimeSettingsAndWritesNoFile`, with `readWorkspaceMembers`, `writeSettingsAt` and `workspaceSettings`.
It gains three sequential subtests, each run inline before the parallel ones resume, so each puts its own builder back on its own `t.Cleanup` before any sibling runs:
one sets `SetWorkspaceBuilder(nil)` and shows a regeneration writes and removes no workspace file and still returns the path;
one installs a builder whose `Build` fails for the beam's file and shows the regeneration returns `build workspace of beam <slug>: …` and writes no file, the hub file included, as D13's "a builder that fails is a regeneration failure" asks;
and one asserts, under the echo builder, a first regeneration's printed mutation entries as a literal list, the hub file and the beam file written, written against today's code with the bytes the echo builder gives (D4, D5).
`regenerateHub` regenerates under the installed echo builder.
`TitlesWorkspacesWithoutAShortnamePrefixWhenTheBoardRecordsNone` reads the title from `HubWorkspaceFilesForTest`.

With no builder in fabricengine's other tests, a regeneration writes no workspace file, so the literal mutation lists that named it drop that line:
`TestRemove_Snapshot` (`remove_snapshot_integration_test.go:132`) and `TestRemoveLocal` (`remove_localmode_integration_test.go:157`).
`slugPermittedRoots` and `checkoutPermittedRoots` list where a verb may write, not what it must, so they stay.

**Tests outside fabric.**
`internal/boardengine_test#TestReconcileOrigin_EndedRuns` drops the `file_written <repo>.code-workspace` entry from its literal list: it installs no builder and reads no workspace file, so its parallel subtests stay.
`TestTearDownLeftovers_RemovesALandedAndACancelledPairAndTheirWorkspaceFolders` reads the hub workspace file: it drops `t.Parallel`, builds its hubs first, then installs `ideengine.Workspace` through `SetWorkspaceBuilder` with the restore on `t.Cleanup`.
`internal/beamcli` test files gain an import of `internal/ideengine`; neither imports the other in production, so no cycle forms.
The four `internal/ideengine` checks that read the file install `&Workspace` the same way, in place of `InstallWorkspaceContent(WorkspaceContent)` in the two that had it; `TestSpawnScenario` and `TestSpawnAnchoredScenario`, which call them, build their hubs first and are sequential already.

`TestBuildWorkspaceFile` (tier0, parallel, over `t.TempDir` settings files) holds the moved rules with rows for:
the hub file splicing the prime's settings, its title and the prime colour;
a beam file splicing the beam's own settings and the beam colour, and the prime's when the beam has none or its `Anchor` is empty;
the tasks member run in `Anchor` with the stubbed `LymBinary`'s path, the root subject for the hub file, and none with an empty `Anchor`;
unreadable prime settings returned as the error;
and `Workspace.Written` naming `.vscode/settings.json` and `.vscode/tasks.json`.
It takes the rows of `TestWorkspaceContent` (`workspacecontent_test.go`), which goes with the hook it tested.
`TestBuildWorkspaceFile_WarnsAboutRelativeSettingKeys` (tier0, sequential, since `logcapture.Capture` redirects the process-wide logger) asserts the hub file's relative-keys warning.
They add about 0.05 seconds to a tier0 run.
The adapter test against the real builder (D13) is the spawn scenario: `checkPrimeWritesHubWorkspace` and `checkBeamOpensBeamWorkspace` gain the assertions that the hub file and the beam's marked file carry the tasks member, and that a second regeneration records no write.

**ImpactSummary:** fabricengine drops its last `internal/vscode` import and the workspace-content hook for an exported builder seam whose nil writes nothing; `cmd/lym`, `internal/ideengine` and the tests that read or record the hub workspace file in fabricengine, beamcli and boardengine change with it.

**Commit:** 2: fabric: build the hub workspace file through the IDE module's builder seam
