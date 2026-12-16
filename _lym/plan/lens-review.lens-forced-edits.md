```yaml
lens: forced-edits
outcome: reported
```

Task: forced-edits lens over the plan for the `lymnet` module.

1. **BLOCKING — card 4, `tempdir` tests: import cycle.**
   - The card declares `plan:lymnet/internal/tempdir#TestMain`, in package `tempdir`, next to the in-package `TestRunDirectories`.
   - That `TestMain` must call `testmain.Main`, and `lymnet/testkit/testmain` imports `lymnet/internal/tempdir` for `tempdir.NewRun`. Go refuses this as "import cycle not allowed in test", so the card's own gate fails.
   - The handle has to be `plan:lymnet/internal/tempdir_test#TestMain`. `TestRunDirectories` may stay in-package, since `tiercheck` imports nothing of the module.

2. **BLOCKING — cards 8 and 15 and the shared decision `versions-and-go-sum`: a plain tidy breaks card 2's guard.**
   - `fsnotify` v1.9.0's go.mod requires `golang.org/x/sys v0.13.0`, and `x/crypto` v0.50.0's requires v0.43.0. Lym's `go.mod` requires v0.45.0.
   - `go mod tidy` in `lymnet` therefore adds an indirect `x/sys` at v0.13.0 (card 8) or v0.43.0 (card 15).
   - `networkModuleFailures` fails any version other than lym's, and its `//lym:watch go.mod lymnet/go.mod` runs it on exactly these cards.
   - The cache also holds no `x/sys` v0.13.0 (neither `.mod` nor `.zip`), which falsifies the decision's "so the module cache already holds it".
   - Neither card pins `x/sys` at v0.45.0. Card 15 names only `x/crypto` and `go-cmp`.

3. **BLOCKING — card 22: missing registration in `cmd/lym#allowedSpawners`.**
   - The new `tier0` test holds parsed sources that call `exec.Command`, `exec.CommandContext` and `spawn.Command`.
   - `tierPurityFailures` matches `bannedTokens` as raw text, strings included. The last of those three joins `bannedTokens` in card 21.
   - Every sibling guard file with such fixtures has an entry, for example `cmd/lym/spawnobservability_test.go`, `cmd/lym/interactivespawn_test.go` and `cmd/lym/checkedcall_test.go`.
   - Without one, `TestTierPurity_UntaggedTestsSpawnNothing` fails at `darn-guards` and `finalize`. Card 22 lists no `Edit` group at all.

4. **LOW — card 19: `internal/gatecore` comments become false.**
   - `recordPass` and `carriesOverInert` will set `InTierModule` for a nested module, and `RanAllTargets` against `nestedAllTargets`.
   - These comments still say the module is "the tier's own" and the targets "exactly the tier's all_targets": `internal/gatecore/green.go:83`, `:85`, `:93`, `:154`, `:156`, and the docs of `CarriesOverInert` and `EntryForPass`.
   - No card lists `internal/gatecore#InertCarryFacts`, `#EntryFacts`, `#CarriesOverInert` or `#EntryForPass`.

5. **LOW — card 10: `docs/overview.md:405` becomes false.**
   - It calls `internal/lymdirs` "a zero-import leaf", and card 10 makes it import `lymnet/netdirs`.
   - Card 10 edits only the package doc. Cards 13, 14, 15 and 25 edit the overview, but none names this line.

6. **LOW — card 3: the scan descriptions in `pattern/PATTERN-lym-files.md` become false.**
   - The "Temp root" section says the bare temp scan covers every Go file outside `internal/lymtemp`. The "Filesystem links" section says each raw call outside `internal/fslink` is reported.
   - Card 3 exempts `lymnet/internal/tempdir/` and `lymnet/internal/links/` too, and lists no pattern file.
   - Card 14 changes the links section only for the mirror. Card 16 changes only "Machine-wide state".

7. **LOW — card 20: other descriptions of the Go dependency read still name one `go.sum`.**
   - `internal/langtable/langtable.go:136` says "the module versions of the worktree's go.sum".
   - `internal/farmwire/runmessages.go:53` says "the module versions of its go.sum".
   - `docs/languages.md:206` says "the module versions of the go.sum".
   - The card covers only `farmlisten` and `farmdoc.go`.

8. **LOW — card 1: `internal/tierlint#WayForward` and `#FileFailure` name only `tiergate.Require`.**
   - The lint now judges module test files too. A module author who breaks the rule is told to use a package the module cannot import.
   - Neither member is listed.

9. **LOW — card 6 (outside this lens): the undefined-flag child leaves its run directory behind.**
   - `testmain.run` takes the run directory before `m.Run`, and `m.Run` parses flags and exits 2 on an unknown one, so the removal never runs.
   - The directory stays until a later sweep past the 10-minute age, against `scribe:testing`'s "Leave nothing behind".

Tool calls:
- Resolved every plain glyph of the plan with `lym quarry`, listed five `doc.go` files, and read the cached `.mod` files of `flock`, `fsnotify` and `x/crypto` with the cached `x/sys` versions. My context held neither the resolutions of most listed glyphs nor those requirements.
- Searched for the callers of the re-signed members, every use of the names card 16 deletes, and prose about `internal/lymdirs`. The pre-read covered these only in part.
- Searched for descriptions of `go.sum` and `all_targets`, for packages missing from the overview tree, and for `tiergate` mentions in `testcover`, `testtiming` and `contracts`. The pre-read had not covered them.
