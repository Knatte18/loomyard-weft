# Card 6 — gaterun-prebuild-stray

**Rename:**
- `internal/gatecli/prebuild.go` -> `internal/gaterun/prebuild.go`
- `internal/gatecli/prebuild_test.go` -> `internal/gaterun/prebuild_test.go`
- `internal/gatecli/strayfiles.go` -> `internal/gaterun/strayfiles.go`

**Create:**
- `plan:internal/gaterun#PrebuildLym` -> `func PrebuildLym(ctx context.Context, goBinary, root string, parallel int, storeDir string, pipeWait time.Duration, env []string) (bin string, cleanup func(), err error)`
- `plan:internal/gaterun#FileSHA256` -> `func FileSHA256(path string) (string, error)`
- `plan:internal/gaterun#UntrackedFiles` -> `func UntrackedFiles(root string) (map[string]bool, bool)`
- `plan:internal/gaterun#StrayLine` -> `func StrayLine(before map[string]bool, root, tier string) string`
- `plan:internal/gaterun#TestStrayLine` -> `func TestStrayLine(t *testing.T)`

**Delete:**
- `internal/gatecli#TestStrayFilesLine`
- `internal/gatecli#TestCheckStrayFiles`

**Edit:**
- `internal/gatecli#runTierChecked`
- `internal/gatecli#runInvocations`
- `internal/gatecli#runTierCopies`
- `internal/gatecli#TestRunTierCheckedHoldsEveryAttemptToTheFirstListing`
- `internal/gatecli/doc.go`
- `internal/gaterun/doc.go`

**Intent:** Finish D1's move: the prebuilt `lym` and the stray-file check go to `internal/gaterun`.
Run `git mv` on the three files first.
`prebuildLym` becomes `PrebuildLym`, and `fileSHA256` becomes `FileSHA256`, which `lym gate farm pair` and the farm server's build id use too.
The store helpers move unexported, and `TestStorePrebuilt` moves with `prebuild_test.go`.
`needsPrebuiltLym`, `invocationsUseLymBinary` and `isDirectoryTarget` read `gatecli`'s `tierRun` and `invocation`, so they stay in `gatecli`: cut them out of the moved file into `tierrun.go`, and cut `TestInvocationsUseLymBinary` into `tierrun_test.go`, before the package clause changes.
`buildRoot` stays in `gatecli` the same way.
`untrackedWorktreeFiles` becomes `UntrackedFiles`, and `strayFilesLine` moves unexported with its text unchanged and renders the line `StrayLine` returns.
`StrayLine` lists the untracked, non-ignored files under root after a run and returns the line naming those `before` lacks, or "" when there are none or git cannot list the files.
`checkStrayFiles`, which reads `gatecli`'s `tierResult` and `testRequest`, is folded into `runTierChecked`: it calls `StrayLine` and, for a non-empty line, does what `checkStrayFiles` did, the log, stderr, causes, `strayLine` and the exit code.
`untrackedBeforeRun` stays in `gatecli`, cut into `tierrun.go`, and calls `UntrackedFiles`;
`TestRunTierCheckedHoldsEveryAttemptToTheFirstListing`, which takes its listing through `untrackedWorktreeFiles`, calls `gaterun.UntrackedFiles`.
`runInvocations` and `runTierCopies` call `PrebuildLym`.
Every line keeps its text, so `strayfiles_integration_test.go`'s assertions through `runTier` and `TestRunGreenAwareFailsATierThatLeavesAStrayFile` keep passing unchanged.
`gatecli`'s doc.go `# Stray files` and its prebuilt-`lym` paragraph name `gaterun` as their home, and `gaterun`'s doc gains both.

Tests: `TestStrayLine`, tier0, takes the rows of the deleted `TestStrayFilesLine` and calls `strayFilesLine` inside package `gaterun`, running no git:
one name, a quoted name with a comma or a newline, and twelve names capped at ten with the count.
`TestRunTierStrayFiles` and `TestRunGreenAwareFailsATierThatLeavesAStrayFile` keep covering `StrayLine` and the check folded into `runTierChecked` through `runTier`,
the rows of the deleted `TestCheckStrayFiles` included: a new file fails a passing result, a failing exit code is kept, and a directory outside every repository is left unchecked.

**ImpactSummary:** Moves the prebuild and stray-file files into gaterun; four gatecli call sites retarget, three tierRun-bound helpers stay put, and line text and tier behaviour are unchanged.
