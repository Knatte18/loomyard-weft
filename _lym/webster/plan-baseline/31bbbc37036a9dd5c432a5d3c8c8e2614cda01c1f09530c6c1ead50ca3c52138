# Card 2 — workspace-builder-seam

**Create:**
- `plan:internal/fabriclayout#WorkspaceFile` -> `type WorkspaceFile struct`
- `plan:internal/fabriclayout#BeamWorkspaceMark` -> `const BeamWorkspaceMark = "lym.generated"`
- `plan:internal/fabricengine#WorkspaceBuilder` -> `type WorkspaceBuilder struct`
- `plan:internal/fabricengine#installedWorkspaceBuilder` -> `var installedWorkspaceBuilder atomic.Pointer[WorkspaceBuilder]`
- `plan:internal/fabricengine#SetWorkspaceBuilder` -> `func SetWorkspaceBuilder(builder *WorkspaceBuilder) (restore func())`
- `plan:internal/fabricengine#hubWorkspaceFiles` -> `func hubWorkspaceFiles(l *lymcwd.Location, prime string, layout fabriccore.HubWorkspaceLayout) ([]fabriclayout.WorkspaceFile, error)`
- `plan:internal/fabricengine#HubWorkspaceFilesForTest` -> `func HubWorkspaceFilesForTest(l *lymcwd.Location) ([]fabriclayout.WorkspaceFile, error)`
- `plan:internal/ideengine#CheckPrimeSettings` -> `func CheckPrimeSettings(primeAnchor string) error`
- `plan:internal/ideengine#BuildWorkspaceFile` -> `func BuildWorkspaceFile(file fabriclayout.WorkspaceFile) ([]byte, error)`
- `plan:internal/ideengine#Workspace` -> `var Workspace fabricengine.WorkspaceBuilder`
- `plan:internal/ideengine#TestBuildWorkspaceFile` -> `func TestBuildWorkspaceFile(t *testing.T)`
- `plan:internal/ideengine#TestBuildWorkspaceFile_WarnsAboutRelativeSettingKeys` -> `func TestBuildWorkspaceFile_WarnsAboutRelativeSettingKeys(t *testing.T)`
- `plan:internal/ideengine#TestRegenerateHubWorkspace_WritesTheBuiltFiles` -> `func TestRegenerateHubWorkspace_WritesTheBuiltFiles(t *testing.T)`
- `plan:internal/ideengine#TestFabricVerbsRegenerateHubWorkspace` -> `func TestFabricVerbsRegenerateHubWorkspace(t *testing.T)`
- `plan:internal/ideengine#TestCloneReset_CountsTheEditorFilesAsLyms` -> `func TestCloneReset_CountsTheEditorFilesAsLyms(t *testing.T)`

**Edit:**
- `internal/fabricengine#RegenerateHubWorkspace`
- `internal/fabricengine#regenerateHubWorkspace`
- `internal/fabricengine#markBeamWorkspace`
- `internal/fabricengine#carriesBeamMark`
- `internal/fabricengine#lymWrittenInPrime`
- `internal/fabricengine#removeStaleBeamWorkspaces`
- `internal/fabricengine#Topology.Add`
- `internal/fabricengine/doc.go`
- `cmd/lym#newRoot`
- `cmd/lym#TestPersistentPreRunE_InstallsSeams`
- `internal/fabricengine_test#TestRegenerateHubWorkspace`
- `internal/fabricengine_test#assertFolders`
- `internal/fabricengine_test#requireFolderNames`
- `internal/fabricengine_test#TestAnchorChange`
- `internal/fabricengine_test#TestRemove_Snapshot`
- `internal/fabricengine_test#TestRemoveLocal`
- `internal/fabricengine_test#leaveLymsIgnoredFiles`
- `internal/fabricengine_test#TestCloneOneURL_JoinsTheNamespacedHub`
- `internal/ideengine#checkPrimeWritesHubWorkspace`
- `internal/ideengine#checkBeamOpensBeamWorkspace`
- `internal/ideengine#checkPrimeSeedWritesHubWorkspace`
- `internal/ideengine#checkPrimeSplicesSettingsAndRegenerates`
- `internal/ideengine#checkPrimeWriteFailure`
- `internal/ideengine#checkPrimeSettingsReadFailure`
- `internal/ideengine#checkSkipsTrackedVSCode`
- `internal/ideengine#checkTaskSlugOpensBareFolder`
- `internal/ideengine#checkBeamWithoutReadableOriginOpensBareFolder`
- `internal/beamcli#TestTearDownLeftovers_RemovesALandedAndACancelledPairAndTheirWorkspaceFolders`
- `internal/boardengine_test#TestReconcileOrigin_EndedRuns`

**Delete:**
- `internal/fabricengine#WorkspaceContent`
- `internal/fabricengine#installedWorkspaceContent`
- `internal/fabricengine#InstallWorkspaceContent`
- `internal/fabricengine#workspaceMembers`
- `internal/fabricengine#beamWorkspaceSettings`
- `internal/fabricengine#beamWorkspaceMark`
- `internal/fabricengine#addFailAfterWarpHook`
- `internal/fabricengine#SetAddFailAfterWarpHookForTest`
- `internal/ideengine#WorkspaceContent`
- `internal/ideengine/workspacecontent_test.go`
- `internal/fabricengine/verbs_regenerate_integration_test.go`
- `internal/fabricengine_test#readWorkspaceFolders`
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
- `internal/ideengine#TestSpawnScenario`

**Intent:** Cut `internal/vscode` out of `internal/fabricengine` with the workspace builder seam (D13), the one optional seam this cut adds.
`hubworkspace.go` and `clone.go` hold fabricengine's only `internal/vscode` uses (`grep -rn internal/vscode internal/fabricengine --include=*.go` finds those two non-test files and `hubworkspace_integration_test.go`), and this card ends all three.
Fabric's tests install no builder: every assertion on a written, removed or recorded workspace file, and on a failing builder, moves to `internal/ideengine` tests that drive the real `ideengine.Workspace` (the parent's added entry "Workspace file assertions live in ideengine tests").
That entry, not the acceptance criterion that a moved cross-module test runs in the package of the module it pins, places these tests of fabric's verbs in `internal/ideengine`, and the change description says so.

**The seam.**
`fabriclayout.WorkspaceFile` is one workspace file as fabric describes it: `Beam string` (`""` for the hub's own file), `Folders []WorkspaceFolder`, `Title string` (today's `workspaceWindowTitle`, which stays fabric's), `Anchor string` (the absolute anchor path of the file's worktree, `""` for a beam whose anchor cannot be read) and `PrimeAnchor string` (the prime's absolute anchor path).
`fabriclayout.BeamWorkspaceMark` replaces the unexported `beamWorkspaceMark`, so the IDE module refuses the mark by fabric's own name; `removeStaleBeamWorkspaces`' doc comment names it.
`fabricengine.WorkspaceBuilder` is a struct of `Check func(primeAnchor string) error`, which reads what the builder needs from the prime before anything is locked or built; `Build func(file fabriclayout.WorkspaceFile) ([]byte, error)`, which returns one file's bytes; and `Written []string`, the anchor-relative slash paths the IDE module writes in a worktree and git ignores.
`WorkspaceBuilder`'s doc states the contract of `Build`'s bytes: one JSON object whose first line is a bare `{`, which `markBeamWorkspace`'s prefix splice relies on; `markBeamWorkspace` keeps that splice.
`SetWorkspaceBuilder` stores the builder for the process through `installedWorkspaceBuilder`, accepts nil, and returns a restore of the value before, as the required seams' setters do.
`InstallWorkspaceContent`, its hook type and `workspaceMembers` go: the builder adds the members itself.
`InstallPairFolderNamer` stays, since folder names are fabric's vocabulary.

**The regeneration.**
`regenerateHubWorkspace` keeps its order: the prime and its anchor are resolved, the installed builder's `Check` runs on the prime's anchor path where today's prime settings read runs, the namer's names are read before the lock, the lock is taken when the board is present, and card 1's layout is read under it.
A nil `Check` is skipped.
A `Check` error is returned as it stands, with no prefix, so an unreadable prime settings file still fails before `lockHubWorkspace` creates and records its lock file, with today's `read prime settings: …` text (D5; the parent's added entry "Prime settings failure keeps its order and text").
`hubWorkspaceFiles` then describes the hub file and one file per beam in layout order, with today's beam anchor read: a beam whose anchor cannot be read is logged as today and gets an empty `Anchor`.
With no builder installed the regeneration stops there, returning the hub file's path and writing and removing no workspace file; no fabric rule reads the file, so fabric's own state stays right (D13).
With a builder, every file is built before any is written, as today: a `Build` error is returned wrapped `build workspace: %w` for the hub file and `build workspace of beam %s: %w` for a beam's, and nothing is written.
Each beam file's bytes are marked with `markBeamWorkspace`, the hub file and the beam files are written through `writeHubWorkspace` only when their bytes change, a write is recorded as today, and `removeStaleBeamWorkspaces` runs last.
So a builder that fails is a regeneration failure, which `regenerateAfterVerb` and the direct callers handle as today.
`HubWorkspaceFilesForTest`, in `export_test.go`, runs the same prime read, lock and layout read and returns the files it would hand the builder, building none.

`lymWrittenInPrime` takes the editor paths from the installed builder's `Written`, joined under the prime's anchor as today, in place of its two `vscode` constants; with no builder it lists none, so a process without the builder names those files as work (D5 binds only a process with every seam).
`leaveLymsIgnoredFiles`, the fixture of `TestCloneOneURL_JoinsTheNamespacedHub`'s no-work cases, stops writing `.vscode/settings.json` and `.vscode/tasks.json`: in fabricengine's test binary no builder names them lym's, and the fixture keeps the other files lym writes whatever is installed.
So that test's `IgnoredFilesBesideTheOnesLymWrites` row wants `ignored files in <prime>: .vscode/, secret.env`:
with no builder no written path sits under `.vscode/`, so `ignoredWork` keeps the wholly ignored directory as one entry.
The row's assertion that a foreign file beside lym's editor files is named alone moves to `TestCloneReset_CountsTheEditorFilesAsLyms` below.

**The add's failure hook.**
`addFailAfterWarpHook`, its check in `Topology.Add` and `SetAddFailAfterWarpHookForTest` go: their one caller, `TestVerbsRegenerateHubWorkspace`'s `AddFailedByTheHookStillRegenerates`, moves to `internal/ideengine`, which cannot reach a fabricengine test export, and fails the add through git state instead (below).

**The IDE module.**
`ideengine.CheckPrimeSettings` reads the prime's settings at `primeAnchor` with `vscode.ReadSettings` and returns a failure as today's `read prime settings: %w`.
`ideengine.BuildWorkspaceFile` is today's IDE half, moved:
it reads the settings of `file.Anchor` with `vscode.ReadSettings`, and for a beam whose own settings are absent or unreadable (the latter logged as today) or whose `Anchor` is empty, the settings of `file.PrimeAnchor`;
an unreadable prime settings file is its error too, `read prime settings: %w`, which the check before it leaves only to a file changed between the two reads;
for the hub file it logs today's warning when `vscode.RelativeSettingKeys` finds relative keys;
it splices the look with `vscode.WorkspaceSettings(settings, file.Title)`;
its members are today's `WorkspaceContent` member, the "tasks" member from `vscode.WorkspaceTasks` run in `file.Anchor`, or none when `Anchor` is empty;
it refuses a member named `fabriclayout.BeamWorkspaceMark`, a fail-loud wiring guard no input reaches, since its one member is "tasks";
and it returns `vscode.BuildWorkspace(file.Folders as vscode folders, settings, members)`.
`ideengine.Workspace` is `{Check: CheckPrimeSettings, Build: BuildWorkspaceFile, Written: [.vscode/settings.json, .vscode/tasks.json]}`, spelled from `vscode.ConfigDirName`, `vscode.SettingsFileName` and `vscode.TasksFileName`.
`ideengine.WorkspaceContent` goes with the hook; `cmd/lym/main.go` was its only caller.
Nothing in `internal/ideengine` spells a bare side token, which the vocabulary scan refuses outside fabric's owner set.

`cmd/lym#newRoot` installs `fabricengine.SetWorkspaceBuilder(&ideengine.Workspace)` in place of `InstallWorkspaceContent`, beside `InstallPairFolderNamer`, and `TestPersistentPreRunE_InstallsSeams` wants `fabricengine.SetWorkspaceBuilder` in place of `fabricengine.InstallWorkspaceContent`.
`internal/fabricengine/doc.go`'s sentence naming `InstallWorkspaceContent` and `PairFolderNamer` names `SetWorkspaceBuilder` and `PairFolderNamer`, and says a regeneration with no builder writes no workspace file.

**Tests in fabric.**
No fabricengine test sets the builder, so in fabricengine's test binary every regeneration writes and removes no workspace file, and every test stays as parallel as it is today.
A test that checks the layout fabric hands the builder asks `HubWorkspaceFilesForTest`:
every `TestRegenerateHubWorkspace` subtest that asserts folder names or a title (`grep -n 'assertFolders\|requireFolderNames\|window.title' internal/fabricengine/hubworkspace_integration_test.go`) asserts them on the files it returns, with `assertFolders` and `requireFolderNames` taking those files in place of a path;
`ListsFolderAddedWhileWaitingForTheLock` calls it in its goroutine in place of `RegenerateHubWorkspaceWithinForTest`, since it takes the lock the same way;
`WritesABeamFileAndListsItsMembersInTheHubFileToo` keeps its folder lists there and drops its generated-mark assertion, which moves to `internal/ideengine`;
`PlacesAReanchoredBeamAtItsOwnAnchorFromAnyWorktree` keeps its folder assertions there and drops its assertion that a regeneration from another worktree leaves the written hub and beam files' bytes unchanged (`hubworkspace_integration_test.go:535-565`), which moves to `internal/ideengine`;
`GivesABeamMadeByMarkBeamItsFileOnTheNextRegeneration`, which asserts a beam file absent and then written, moves whole to `internal/ideengine`.
`TestRegenerateHubWorkspace` gains one subtest, the nil-builder case: on a hub with a beam, a regeneration writes neither the hub file nor the beam's file and returns the hub file's path.
It loses the subtests whose rule moves to the IDE module or to `internal/ideengine`'s tests below:
`CarriesNoTasksKeyWithNoHookInstalled`, `HandsTheHookTheBeamSlugAndAnchorOfEachFile`, `RefusesAHookMemberOfABeamFileAndWritesNoFile`, `WarnsAboutRelativeSettingKeys`, `SplicesTheBeamsOwnSettingsIntoItsFileAndThePrimesWhenItHasNone`, `FailsOnUnreadablePrimeSettingsAndWritesNoFile`, `RemovesOnlyAMarkedBeamFileOfAGoneBeam` and `RecordsAWriteOnlyWhenTheBytesChange`, with `readWorkspaceMembers`, `writeSettingsAt` and `workspaceSettings`.
`FailsWhenThePrimeCannotBeResolvedAndWritesNoFile` moves whole to `internal/ideengine`.
`FailsWhenTheLockStaysHeldAndWritesNoFile` keeps its error assertion and drops its no-file assertion, which holds trivially with no builder:
its held lock needs `RegenerateHubWorkspaceWithinForTest`'s short wait, which `internal/ideengine` cannot reach, and the moved prime-settings and prime-resolution rows hold that a regeneration failing before the build writes no file.
The commit records that drop as a `Loosened-Check` line.
`RecreatesTheScratchDirAndRecordsTheLockFileOnce` stays: the lock file is fabric's own.
`TestAnchorChange`'s subtest at `anchorchange_integration_test.go:211` drops its read of the hub workspace file, which moves to `internal/ideengine` below, and stays parallel.
`TestVerbsRegenerateHubWorkspace` moves to `internal/ideengine` with its file.
A fabricengine test helper left with no caller goes (`grep -n '<helper>(' internal/fabricengine/*_test.go`), `readWorkspaceFolders` among them.

With no builder in fabricengine's tests, a regeneration writes no workspace file, so the literal mutation lists that named it drop that line:
`TestRemove_Snapshot` (`remove_snapshot_integration_test.go:132`) and `TestRemoveLocal` (`remove_localmode_integration_test.go:157`).
`slugPermittedRoots` and `checkoutPermittedRoots` list where a verb may write, not what it must, so they stay.

**Workspace file tests in `internal/ideengine`.**
Each test below runs under D13's sequential rule: it builds or copies every hub it needs first, then installs `&Workspace` through `SetWorkspaceBuilder` with the restore on its own `t.Cleanup`, and calls no `t.Parallel` at its top level;
its parallel subtests run under that builder before the cleanup puts it back.
It provokes a builder failure only through the settings files the real builder reads.
Each takes into `internal/ideengine`'s test files the helpers it needs: a folder reader over the real file's JSON, the portal check, the recorded-write check and the tracked-dirt plant.

`TestFabricVerbsRegenerateHubWorkspace` (tier1) is `TestVerbsRegenerateHubWorkspace` moved with its subtests and assertions, so the verbs' regeneration on every exit that regenerates today, a rollback included, is asserted on the real builder's file (D13).
Its top level copies one hub of each template its subtests copy before it installs the builder; `CloneHoldsTheFile` makes its hub through the clone it asserts on.
Two subtests change:
`AddFailedByTheHookStillRegenerates` becomes `AddFailedAfterTheCodeWorktreeStillRegenerates`: it sets a refusing pre-commit hook on the records store through `core.hooksPath`, as fabricengine's `refuseRecordsCommits` does, so the add fails at the records commit after the code worktree, the records worktree and the junctions exist;
it keeps its folder assertion and gains one that `Add`'s error carries `commit parent branch record: `, today's text, which fails if a rollback step's or the regeneration's error replaces the add's own.
`FailedRegenerationWarnsAndLeavesTheVerbResultAlone` keeps planting a directory at the prime's `settings.json`, which the real `Check` refuses.
It gains `AnchorChangeListsThePairAtItsNewAnchor`, the assertion `TestAnchorChange`'s subtest drops: on a hub whose code store holds a `sub` directory, built as `anchorchange_integration_test.go`'s `anchorTemplate` builds it, `Topology.BeginAnchorChange` of a pair to `sub`, `Apply` and `Close`, and the hub file then names `<pair>/sub`.
No other test asserts that an anchor change regenerates (`anchorchange.go`'s `wireAtTarget`).

`TestRegenerateHubWorkspace_WritesTheBuiltFiles` (tier1) holds the write rules over the real builder, each as a subtest:
`RemovesOnlyAMarkedBeamFileOfAGoneBeam` and `RecordsAWriteOnlyWhenTheBytesChange`, moved with their assertions, the second keeping its changed prime `settings.json` step, which the real builder splices;
the beam file's generated mark and the hub file's lack of it, from `WritesABeamFileAndListsItsMembersInTheHubFileToo`;
`GivesABeamMadeByMarkBeamItsFileOnTheNextRegeneration`, moved;
a reanchored beam's hub and beam files left byte for byte unchanged by a regeneration from another worktree, from `PlacesAReanchoredBeamAtItsOwnAnchorFromAnyWorktree`;
`FailsOnUnreadablePrimeSettingsAndWritesNoFile`, which on a fresh hub with no hub workspace lock file also asserts the error is `read prime settings: …` with no prefix and that the regeneration records no lock file entry, the order the parent's added entry "Prime settings failure keeps its order and text" keeps;
`FailsWhenThePrimeCannotBeResolvedAndWritesNoFile`, moved;
and a first regeneration's printed mutation entries as a literal list, the hub file and the beam file written, written against today's code (D4, D5).
No settings state makes `Build` fail once `Check` passed, since both read the same prime settings file:
a beam's unreadable settings are logged, not returned;
`vscode.WorkspaceSettings` returns settings that are no JSON object unchanged;
and `vscode.BuildWorkspace` refuses only a member named `folders` or `settings`.
So the `build workspace: %w` and `build workspace of beam %s: %w` wraps have no test, a bound the change description names.

`TestCloneReset_CountsTheEditorFilesAsLyms` (tier1) holds `lymWrittenInPrime`'s two branches:
on a hub whose prime ignores `/.vscode/` and holds `.vscode/settings.json` and `.vscode/tasks.json`, first, with the builder unset through `SetWorkspaceBuilder(nil)`, a `--reset` clone through `fabricengine.CloneHub` refuses naming `.vscode/` as work, since a wholly ignored directory is one entry (`clone.go`'s `ignoredWork`), and leaves the hub as it was;
then, with `&Workspace` installed and `.vscode/launch.json` added, the same clone refuses naming `.vscode/launch.json` and neither editor file, the assertion `IgnoredFilesBesideTheOnesLymWrites` gives up;
then, with `.vscode/launch.json` removed, the same clone passes the hub-work refusal and resets the hub.
The test leaves the hub with no other work origin lacks as fabricengine's `pushRecordsStore` does, by running `git push origin` in `h.PrimeRecords()` through `internal/gitkit`, which `internal/ideengine`'s tests already import.
Unverified: that the edited row and the moved assertion each fail once the code they cover is broken; no test was run.

**Tests outside fabric.**
`internal/boardengine_test#TestReconcileOrigin_EndedRuns` drops the `file_written <repo>.code-workspace` entry from its literal list: it installs no builder and reads no workspace file, so its parallel subtests stay.
`TestTearDownLeftovers_RemovesALandedAndACancelledPairAndTheirWorkspaceFolders` reads the hub workspace file: it drops `t.Parallel`, builds its hubs first, then installs `ideengine.Workspace` through `SetWorkspaceBuilder` with the restore on `t.Cleanup`.
`internal/beamcli` test files gain an import of `internal/ideengine`; neither imports the other in production, so no cycle forms.
Every `internal/ideengine` spawn check that reads a workspace file installs `&Workspace` the same way, in place of `InstallWorkspaceContent(WorkspaceContent)` in the two that had it.
`grep -n 'HubWorkspacePath\|BeamWorkspacePath' internal/ideengine/*_test.go` finds them, and every check it hits installs the builder but `resetPrimeEditorState`, which only removes the file;
`checkPrimeWriteFailure` (it wants the "write workspace file" error, which needs a builder's bytes to write) and `checkPrimeSettingsReadFailure` (it wants the spawn to fail on the planted `settings.json` directory and write no file, which holds trivially with no builder) install it too.
At this commit the search finds `checkPrimeWritesHubWorkspace`, `checkBeamOpensBeamWorkspace`, `checkPrimeSeedWritesHubWorkspace`, `checkPrimeSplicesSettingsAndRegenerates`, `checkPrimeWriteFailure`, `checkPrimeSettingsReadFailure`, `checkSkipsTrackedVSCode`, `checkTaskSlugOpensBareFolder` and `checkBeamWithoutReadableOriginOpensBareFolder`.
The last two assert that nothing wrote a file, which holds trivially with no builder:
under the builder, `checkTaskSlugOpensBareFolder`'s unchanged hub file fails once a task seed or spawn regenerates, which `seed` skips today for a pair that is no beam (`internal/ideengine/spawn.go`);
`checkBeamWithoutReadableOriginOpensBareFolder`'s absent beam file cannot fail once a spawn treats a pair with no readable origin record as a beam,
since the regeneration's layout read (`hubWorkspaceFolders`) lists such a pair as no beam and writes it no file;
the check's `CodeLauncher` assertion, that each spawn launches the bare folder, is what holds that rule.
`TestSpawnScenario` and `TestSpawnAnchoredScenario`, which call them, build their hubs first and are sequential already, and each check's restore runs on its own `t.Cleanup`.
`checkPrimeSettingsReadFailure`'s planted directory fails the spawn at `Spawn`'s own config write, which `seed` runs before it regenerates (`internal/ideengine/spawn.go`):
`vscode.WriteConfig` returns the read error of the directory at `settings.json`, so `CheckPrimeSettings` is not reached, the error names `settings.json`, no workspace file is written, and its assertions hold under the installed builder.

`TestBuildWorkspaceFile` (tier0, over `t.TempDir` settings files) holds the moved rules.
It is not parallel at its top level, since its tasks rows stub `ideengine.LymBinary`, a package-wide variable, as `TestWorkspaceContent` is not (`workspacecontent_test.go`):
those rows run sequentially, each with the restore on `t.Cleanup`, and the rows that read no `LymBinary` run as one parallel group after them.
Its rows:
the hub file splicing the prime's settings, its title and the prime colour;
a beam file splicing the beam's own settings and the beam colour, and the prime's when the beam has none or its `Anchor` is empty;
the tasks member run in `Anchor` with the stubbed `LymBinary`'s path, the root subject for the hub file, and none with an empty `Anchor` (the sequential rows);
unreadable prime settings returned as the error, by `CheckPrimeSettings` and by `BuildWorkspaceFile`;
a built file whose first line is a bare `{`;
and `Workspace.Written` naming `.vscode/settings.json` and `.vscode/tasks.json`.
It takes the rows of `TestWorkspaceContent` (`workspacecontent_test.go`), which goes with the hook it tested.
`TestBuildWorkspaceFile_WarnsAboutRelativeSettingKeys` (tier0, sequential, since `logcapture.Capture` redirects the process-wide logger) asserts the hub file's relative-keys warning.
They add about 0.05 seconds to a tier0 run.
The adapter test against the real builder (D13) is the spawn scenario: `checkPrimeWritesHubWorkspace` and `checkBeamOpensBeamWorkspace` gain the assertions that the hub file and the beam's marked file carry the tasks member, and that a second regeneration records no write.

**ImpactSummary:** fabricengine drops its last `internal/vscode` import, the workspace-content hook and the add's failure hook for an exported builder seam whose nil writes nothing; `cmd/lym` and `internal/ideengine` change with it, the fabric tests that read or record a workspace file move to `internal/ideengine` over the real builder, and the beamcli and boardengine tests that read or record the file change with it.

**Commit:** 2: fabric: build the hub workspace file through the IDE module's builder seam
