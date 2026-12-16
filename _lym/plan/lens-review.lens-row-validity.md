```yaml
lens: row-validity
outcome: reported
```

Task: judge, as the row-validity lens, whether each planned test row reaches its branch, fails on wrong code, and is needed.

1. **BLOCKING — card 4, `tempdir` tests: import cycle.**
   - `plan:lymnet/internal/tempdir#TestMain` sits in package `tempdir` and has to call `testmain.Main`, while `testmain` imports `tempdir` (`tempdir.NewRun`). Go refuses that ("import cycle not allowed in test"), so the package's tests never compile.
   - Fix: declare `TestMain` in `lymnet/internal/tempdir_test`. `TestRunDirectories` may stay in-package.

2. **BLOCKING — cards 2, 4, 8, 15, decision versions-and-go-sum: the guard fails on what `go mod tidy` writes.**
   - Card 2 fails any module requirement whose version differs from lym's. The root `go.mod` requires `golang.org/x/sys v0.45.0`.
   - `fsnotify@v1.9.0.mod` requires x/sys v0.13.0 and `crypto@v0.50.0.mod` requires v0.43.0, so a plain tidy writes one of those as an indirect requirement.
   - Card 8 changes `lymnet/go.mod`, which the guard watches, so its own gate fails. Card 15 can fail the same way.
   - Fix: say that every requirement, indirect ones included, is set to lym's version before tidy (`go get golang.org/x/sys@v0.45.0`).

3. **BLOCKING — card 22, with card 21: the new `tier0` guard breaks tier purity.**
   - The fixture sources of `TestNetworkModule_EachConcernHasItsOwner` hold `exec.Command`, `exec.CommandContext` and `spawn.Command` as text in a `tier0` file.
   - `firstBannedToken` reads raw text (`cmd/lym/tierpurity_test.go`), and every sibling guard with such fixtures has an `allowedSpawners` entry. Neither card adds one, so `TestTierPurity_UntaggedTestsSpawnNothing` fails at `darn-guards` and `finalize`.
   - Fix: card 22 adds the entry and lists `cmd/lym#allowedSpawners`.

4. **MEDIUM — card 18, `TestGateTest_ScopeFlows` step: the `withRerootedTargets` change is untested.**
   - The step runs `./nested` alone. If `withRerootedTargets` still wrote the call's whole list into each invocation (`internal/gatecli/targetpath.go:25-30`), `rerootTarget` would turn `./nested` into `.`, and the step would pass on the wrong code.
   - `TestPlanTierRuns` does not call `withRerootedTargets`.
   - Fix: use `./lib ./nested` and assert `./lib` in the root and `.` in `nested`.

5. **MEDIUM — card 19, `greenCarrySteps` step: the assertion cannot tell the recorded base from the fallback.**
   - `commitOnPrime` fast-forwards the pair (`scopes_integration_test.go`, `scopesHub.commitOnPrime`), so a whole call made there records the commit that is also the merge base. "Derives from the recorded commit" then holds when `wholeBase` finds nothing.
   - Fix: make a commit on the pair before the whole call, and check the derivation line names that commit.

6. **MEDIUM — card 11, `TestInstall` escape check: can turn vacuous.**
   - The test builders set `TempDir` to "a function returning a `t.TempDir()`". If the function calls `t.TempDir()` each time, the check at `internal/lymrelease/install_test.go:398` stats a different, empty directory, and an escaping tar entry goes unseen.
   - Fix: state that the builder takes one directory once and the function returns it.

7. **LOW — card 14, symlink row in `TestMirrorFiles_ReplacesTargetWithExactlyTheListedFiles`: repeats a covered behavior.**
   - `TestHolds/AsInstalled` already mirrors a tar holding `link.md -> SKILL.md` through `MirrorFiles` and compares the tree hash, which covers the raw link text (`holds_test.go` `pluginTar` and `mirrorTar`, `tree.go` `diskTreeFile`). `TestInstall` does too.
   - Fix: drop the row.

8. **LOW — card 24, new `TestFileLength_FailuresNameTheFix` row: repeats `UnlistedPastCap`.**
   - `fileLengthFailures` never reads the path's root (`cmd/lym/filelength_test.go`), so a `lymnet/` key cannot fail for a reason the existing row misses. The planned assertion that the walk yielded a `lymnet/` file is the real check.
   - Fix: drop the row.

9. **LOW — card 6, `TestRunLogsTheStartAndTheEnd`: leaves a run directory behind.**
   - A child started with an undefined flag exits inside `m.Run`'s flag parsing, after `testmain` made its run directory and before it removes it.
   - Fix: start the failing child with a positional argument. `testmain` returns 2 for it before creating anything.

10. **LOW — card 17, new `TestDerive_OverARepository` step: its setup is unstated.**
    - An uncommitted `replace` edit to `go.mod` falls back with "go.mod changed" before the nested file is judged (`internal/impactset/derive.go`, `impactedFor`).
    - Fix: say the step commits the replace and the nested module, and takes that commit as its base.

11. **LOW — card 1, the `tiergate` tests of `Require`: constraint on the new code unstated.**
    - `recordingTB` embeds a nil `testing.TB` and implements only `Helper`, `Fatal` and `Skipf` (`internal/testkit/tiergate/tiergate_test.go`). A `tiercheck.Require` that calls `Fatalf` or `Skip` panics on the nil interface.
    - Fix: say `tiercheck.Require` uses those three calls alone.

Tool calls:
- `greenCarrySteps` and the failure flows in `scopes_integration_test.go`: card 19 extends that step and its body was not in context.
- `TestGreenRecord_NewestWholeAncestor`, the head of `tiers_test.go` and `scenarioConfig`: the fakes and config the new gate rows run on were not shown.
- The rest of `internal/gitkit/hermetic.go` and the farm worktree flow test: needed for the test main's contract and the farm subtest's rig.
- The `go.mod` files of fsnotify, x/crypto and flock in the module cache, plus callers of the re-signed helpers: the versions a tidy selects were not shown.
