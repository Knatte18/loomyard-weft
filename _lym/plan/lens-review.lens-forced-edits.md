```yaml
lens: forced-edits
outcome: reported
```

Lens forced-edits: what each card's change forces outside the members it names.

1. **BLOCKING**, Card 3 (claude-provider-seams): the `loadConfigOrRefuse` re-sign misses one caller.
   - `internal/shuttleengine/claudeengine#UserSetupSource.UserSetup` calls `loadConfigOrRefuse(s.dirs)` at usersetup.go:74.
   - Card 3 lists every other caller: `Claude.Prepare`, `OpenLaunch`, `PromptCacheLifetime`, `KeepWarmCaps`, `PickAccount`, `SwitchAccount`, `ShowAccounts`, `SetAccount` and `RecordStatusLine`. It drops only `UserSetup`, and names only `claudeConfigDir`'s caller as left out.
   - Under the two-argument head `func loadConfigOrRefuse(dirs configengine.Dirs, home string)` the package no longer builds.
   - The gate reports this as `caller-uncovered`.
   - Fix: list `UserSetupSource.UserSetup` on card 3, passing `claudeHomeDir`'s home. Or keep `loadConfigOrRefuse(dirs)` as it is and add a home-taking variant for the engine's methods.

2. **MEDIUM**, Card 9 (llmrec-world): the kit's `sh` spawn file has to log the spawn, and card 9 does not say so.
   - `cmd/lym/spawnobservability_test.go:1-8` requires any production file under `internal/` that calls `exec.Command` to import `internal/logger`. Otherwise the file needs an entry in `spawnObservabilityAllowedSpawners` (line 47). That list already holds `internal/testkit/lymbin/lymbin.go` and `internal/testkit/tmuxkit/tmuxkit.go` (lines 80, 84).
   - A kit's non-test file is a production file to that scan, and `PATTERN-child-processes` asks for the spawn to be logged through `internal/logger`.
   - Card 9 brings in the `os/exec` exemption and edits `TestEnforcement_TestkitInvariant`, but names neither the logged spawn nor an allowlist entry. The landing guard then fails on the hook-spawn file.
   - Fix: state in card 9 that the spawning file logs each `sh` spawn through `internal/logger`.

3. **LOW**, Card 4 (claude-hook-seams): `pattern/PATTERN-test-isolation.md` should be under `**Edit:**`, not `**Extends:**`.
   - The card adds the stamp-time variable inside the existing sentence at `pattern/PATTERN-test-isolation.md:147`, which reads "`CLAUDECODE`, `CLAUDE_CODE_*`, `LYM_TRACE_ID`, `LYM_STRAND_NAME` and `LYM_PARENT`".
   - That rewrites existing text, which the rubric's "Extends on a ref the card rewrites" rule flags. Card 9's new Testkit bullet in the same file is a pure addition and can stay under `Extends`.

4. **LOW**, Card 5 (shuttleengines-caller-seams): `pattern/PATTERN-shuttle-provider-seam.md:25` is left stale.
   - It says `shuttleengines.NewWithSeams` is "the one entry point that builds the set with a caller's hook runner and sandbox probe".
   - Card 5 adds a second entry point, `NewForWorktreeWithSeams`, and a `LaunchSeams.Provider` field that `NewWithSeams` could now carry too. Neither appears in the background, and no card lists that file.
   - Fix: list the file on card 5 and add a sentence naming the caller-seam entry point and `llmrec` as its one caller.

5. **LOW**, Card 6 (tmuxrec-exports): the tmuxrec package doc goes stale for `RecordingFor` recordings.
   - The package doc at `internal/testkit/tmuxrec/tmuxrec.go:12-13` says the text a call hands tmux on standard input holds only the hub directory as a placeholder.
   - The new `Recorder.RecordingFor` holds every bound value in standard input, and `Recorder.Recording`'s doc (record.go:136-138) describes the shared placeholdering pass.
   - Card 6 lists `placeholdCall` and `Recorder.Recording`, but not the file holding the package comment.
   - Fix: list `internal/testkit/tmuxrec/tmuxrec.go`'s package doc on card 6, or have the Intent say the doc keeps that rule for `Recording` alone.

Tool calls made:
- Mapped `LoadConfig`, `loadConfigOrRefuse`, `claudeHomeDir`, `registryHoldsLiveEntry`, `LymBinary` and `newSessionID` call sites to their enclosing glyphs, and searched the repository for the `date -u` stamp text. My context had the call sites only partly, without the `UserSetup` caller.
- Searched for the `inputSleep` comments, `//lym:seam` markers on the touched structs, the `stencilkit.Seed` signature, the tmuxrec `bind`/`placehold` call sites, `NewWithSeams` doc claims and scrub lists in docs. None of these were in context.
- Listed the tmuxkit files and the package clauses of the test files that get new handles, and checked `cmd/lym` for spawn guards. I needed this to check that each handle's package is right and to find registration guards.
- Read the head and allowlist of `cmd/lym/spawnobservability_test.go`, which I had not read before, to confirm the logging rule and its existing kit entries.
