```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. For each function and branch the diff adds or changes, I ran one concrete case step by step.

**Cases run**
- `MissingLayer`: for each layer tenter v0.10.0 can name (`landlock`, `namespaces`, `proc`, `terminal`), the line it prints at `internal/approval/check.go:61` gives back the layer, since every name fits `[a-z]+`. A not-approved line, empty output, or a git stderr without tenter's line gives `""`. Correct.
- `StartThroughReplacement`, a start that passes: returns nil after one start. Correct.
- Same, with `program` empty or relative (a zero Confinement, `c.Tenter == ""`, or a wrapper that is not tenter): `statErr != nil`, so it makes one start and returns its error. A relative path that does resolve still never retries, because the error cannot hold tenter's line. Correct.
- Same, a missing-layer refusal with the file unchanged: `os.SameFile` is true, so it returns the refusal after one start. Correct.
- Same, a missing-layer refusal after the file was renamed over: a new start runs. If that keeps happening, the third start's error is returned without a fourth start. Correct.
- Same, a long-lived caller whose own binary was replaced before the start: `selfexec.LymBinary` uses `os.Executable`, which drops the " (deleted)" suffix (`$GOROOT/src/os/executable_procfs.go:27`). The path therefore names the new file, the exec runs the new binary, and before and after stats are the same file, so there is no retry and none is needed. Correct.
- Same, a time-limit kill: the error holds no tenter line, so there is no retry. Correct.
- `Confinement.runCheck` / `runCheckOnce`: the closure sets the named results on each try and the last try's values are returned. Under `Check`, the probe lock is held across tries. A refused check left nothing running, because `cmd.Run` has returned. Correct.
- `Runner.startOnce` / `startShell`, refused start:
  - `endedShell` closes `requests`, waits, sets `r.cmd = nil` and copies the stderr into `GitError.Stderr`, so `Error()` holds tenter's line.
  - The next try calls `r.stderr.Reset()`.
  - The spool is untouched, since the shell never read a request.
  - `r.broken` is set only by the outer `start` after the retry is over.
  - Under the freeze verb, `FreezeRefusedError.Error()` holds the stderr too.
  - Correct.
- `Runner.startShell`, a start that is not ready in time: the error matches `ErrCheckTimedOut` with no tenter line, so there is no retry. Correct.
- `HostGitStartRefusal`, cause without a missing-layer line: same text and chain as before the change. Correct.
- Same, a cause with the line: gives the new text and wraps the cause, so `errors.Is(err, ErrRefused)` still holds on the check path. The way forward tells the operator to run `tenter approve` to see why the layer is missing. That command does show it: `cli/approve.go:185` prints `&lt;layer&gt;: missing: &lt;reason&gt;`. Correct.
- `checkHostGitStartUnder` and `HostGit.asRefusal`: both branches now go through `HostGitStartRefusal`, and a non-missing cause keeps the old refusal. Correct.
- Test subtest `AReplacedBinaryIsStartedAgainAndAMissingLayerIsNamed`, ordinary flow:
  - Both calls fail without the retry and pass with it.
  - The final `os.Rename(kept, tenter)` renames two hard links of one inode, which POSIX makes a no-op. `tenter` is still the real binary and only `tenter.kept` is left behind.
  - On the failure paths, see finding 1.

**Findings**

1. LOW · design · `internal/fabricengine/broadhostgit_linux_test.go`, the new subtest's `writeStart` and its final `os.Rename(kept, tenter)`.
   The shared `tenter` copy is restored only by the last line of the subtest, not by `t.Cleanup`. If `writeStart` calls `t.Fatal` (on the `os.WriteFile` or `os.Rename` failure), `tenter` is left as the script, or missing right after the first rename. Every later subtest of `TestHostGit_RunsEachOperationOnTheOwnBranchUnderThePolicy` then runs against a binary that refuses for the namespaces layer, or against no binary, and fails for a reason unrelated to its own subject.
   Evidence: diff `003-internal-fabricengine.diff`, the hunk at line 189 (`writeStart`'s `t.Fatal` calls and the trailing rename). Later subtests such as `StagesThroughACopyInAHostPrivateDirectory` use the same `tenter`.

No other findings. Every production function and branch above traced correct.

Tool calls:
- Go's `os/executable_procfs.go` and tenter's `internal/approval/check.go` plus `cli/approve.go`: whether a replaced binary's path keeps " (deleted)", and whether approve shows the missing layer. Neither was in the manifest.
- tenter's layer-name constants: to check that the `[a-z]+` pattern covers every layer name. Not in the manifest.
- A search for tenter's layer-name constants under a second pattern; same reason.

I created no throwaway repository.
