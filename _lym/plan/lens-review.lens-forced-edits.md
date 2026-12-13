```yaml
lens: forced-edits
outcome: reported
```

Lens: forced-edits. I looked for edits each card's change forces that no card lists.

1. **MEDIUM — Card 8, `TestForAgent` row.** The planned `git_shim_dir` row cannot run isolated as written.
   - `internal/tenting_test#TestForAgent` calls `t.Parallel()` (`internal/tenting/tenting_test.go:294`).
   - `forAgent` takes its home directory through a seam (`internal/tenting#forAgent` signature: `tempRoot, home func() (string, error)`).
   - The card fills the placeholder with `EnsureGitShimDir(tenterPath)` → `GitShimDir` → `standalonestate.UserStateDir()`, and that reads the process environment, not the seam.
   - So the row's "shim directory … under the test's home" either writes into the real user state directory, which breaks `PATTERN-test-isolation`, or needs `t.Setenv`, which panics in a parallel test.
   - The card needs one of two fixes: route the shim root through `forAgent`'s home or state seam, or make the row a separate non-parallel test.

2. **LOW — Card 5, `internal/creelengine/doc.go`.** The doc lists the broker verbs verbatim: "They use the verbs broker-start, broker-list, broker-end and broker-relaunch." (`internal/creelengine/doc.go:308`).
   - Card 5's Intent edits only the after-accept paragraph of that file.
   - The verb list must gain `broker-git` once `IsBrokerVerb` admits it.

3. **LOW — Card 1, `pattern/PATTERN-lym-files.md`.** The background's machine-wide state list names each directory under the user state dir, `lymdirs.BrokerRunDirName` among them (`pattern/PATTERN-lym-files.md:101`).
   - Card 1 adds `GitShimDirName` under that directory, but no card lists `pattern/PATTERN-lym-files.md` to add its bullet.
   - The bullet should say the directory holds one directory per lym binary with its `git` script, which the tent reads and executes but never writes.

4. **LOW — Card 4, `TestGitStage_RefusesEveryFormOverAnEmbeddedRepository`.** The test's hub has no builder it can reach.
   - The test lives in `strandbroker_test` and needs "a hub worktree with a slug" whose code store holds a tracked gitlink.
   - The broad-rig helpers (`internal/fabricengine_test#newBroadHub`, `#addBroadPair`) are in another package's tests and cannot be imported.
   - The card names no `hubforge` or `gitkit` member under `**Uses:**` to build that hub.

Tool calls beyond my context:
- `lym quarry resolve`, three times, on the existing glyphs the cards list, to confirm each spelling resolves; all did.
- A grep for exact tented env lines in other tests, the callers of `tentConfinement` and `codeRunConfinement`, gitexec tests pinning the program name, and lymdirs and placeholder scans. I needed the full sets of callers and asserting tests.
- A grep of the `PATTERN-lym-files` background, the broker-verb lists, `TestForAgent`'s setup, the tests that read the shipped policy, and docs saying "four requests". I needed the forced doc and test edits.
- Reads of `cmd/lym/baretemp_test.go`, `internal/autorunfiles/agentpolicy_test.go` and `internal/creelengine/doc.go:300-312`. I wanted to know whether card 8's temp-sibling write and new grant break a guard, and what text the broker-verb list holds.
