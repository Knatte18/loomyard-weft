```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function and branch the diff adds or changes on a concrete input.

**Function and branch list**

- `probeScript`, existing writable dir: makes a file, removes it, reports the path. Correct; `TestConfinement_CheckProbesWrites` runs this case.
- `probeScript`, existing read-only dir, and a regular file opened for append: correct.
- `probeScript`, missing path: walks up to the nearest existing dir, and `t=${t:-/}` stops at `/`. Correct.
- `probeScript`, missing path under a regular file: `t != p`, so it is not reported. Correct, since nothing can be made there.
- `probeScript`, empty `guarded`: the loop never runs and the script exits 0, so `Writable` is empty. Correct.
- `probeScript`, dangling symlink at `p` (ran under the host's `/bin/sh`, dash): **wrong**. It is not reported, yet `: >>p` writes through the link and creates the target.
- `probeScript`, user-owned file at mode 0444 inside a writable dir (ran under dash): **wrong**. It is not reported, yet `chmod u+w` and then a write succeed.
- `probeScript`, a made file that `rm -f` cannot remove: nothing checks the rm, so the probe file stays behind in the guarded dir. The path is still reported. LOW.
- `Check`, exit 0: `checkOf(0, …)` then `writableOf`. Correct.
- `Check`, exit 125 or another code above 0: an `ErrRefused` refusal; `Writable` is unused. Correct.
- `Check`, timeout kill: `ExitCode()` is -1, which gives the non-refusal error, so the launch fails closed. Correct.
- `Check`, tenter not startable: the error is returned. Correct.
- `writableOf`, extra non-path lines in stdout: ignored. Order follows `guarded`, and duplicates are dropped. Correct.
- `writableOf`, empty output: nil. Correct.
- `GrantsFile`, empty or set `ConfigDir`: both texts read correctly inside the refusal sentence. Correct.
- `guardedPaths`, `BoltDir` empty: only the engine's paths, the lym dir and the worktree's git paths. Correct.
- `guardedPaths`, worktree not a repository: skipped. Correct.
- `guardedPaths`, `lymBinary` error: the launch fails with a wrapped error. Correct.
- `guardedPaths`, `launch.GuardedPaths` nil: `slices.Clone(nil)` then append. Correct.
- `guardedPaths` and the probe, on this worktree's real layout: `loomyard/.git/worktrees/tent-policy-probe/` holds no `config.worktree`, and the session must write that dir (index, HEAD). The probe reports the missing file as writable, so every launch is refused. The error's way forward, "list each under read_only", cannot be followed, because tenter drops a missing read-only path (missing: skip, or refuse). **Wrong**: the refusal has no way out.
- `checkSessionStart`, `Writable` non-empty: the error names the paths, the grants file and the approve line, and no session starts. Correct.
- `checkSessionStart`, `guardedPaths` or `checkTenterStart` error: propagated. Correct.
- `TentingChanged` with `Launch{}`, engine path writable: answers true. The orch's `Resume` then launches, `launchWithTenter` refuses on the engine's paths, and `orchengine/restart.go` ends the watcher. **Wrong**: the restart was not held, though the doc says it would be.
- `restartOnTentingChange` / `tenterAcceptsRestart` with `Launch{}`, engine path writable: the check passes. `relaunchUnderAccount` then runs `stopForRelaunch`, which ends the process, and `prepareLaunch` is refused. `endFailedRelaunch` then finalizes the run as died and removes the strand. **Wrong**: the session is stopped and the run ends.
- Codex `Prepare`, `PluginTree` empty or set: nil or one path. Correct.
- `accountGuardedPaths`, empty or set `configDir`: nil or the three paths. Correct.
- `UserSetup.PluginTree`, `configDir` unresolved or set: "" or `<dir>/plugins`. Correct.

**Findings**

1. **BLOCKING · design** · `internal/shuttleengine/tentingrestart.go:72-74` and `:155`. With `Launch{}` the pre-stop check skips the engine's own paths, so a refusal on them comes only after the session is stopped. On the run path, `relaunchUnderAccount` (`accountrelaunch.go:256-268`) stops the process and then `prepareLaunch` fails. `endFailedRelaunch` (`accountrelaunch.go:371-390`) then finalizes the run as died and removes its strand. On the orch path, `orchengine/restart.go` "the watcher ends" when `Resume` fails. Both contradict the new doc comments ("Nothing is then stopped for a restart that would be refused", `tentingrestart.go:55`). A Claude account's `.credentials.json` sits in the account dir, which Claude itself replaces by rename, so that dir must be writable; this makes the case likely for every tented Claude restart.
2. **MEDIUM · design** · `internal/tenting/tenting.go` `probeScript`, the `while [ ! -e ] && [ ! -L ]` stop and the `elif … [ -f "$p" ]` branch. A dangling symlink is never reported, yet a write through it creates the target. I ran it under dash: `: >>link` created `default/settings.json`. `sharedAccountEntries` makes `settings.json` in a numbered account dir such a link whenever the default dir has none, so `accountGuardedPaths` hands it to the probe.
3. **MEDIUM · design** · `internal/tenting/tenting.go` `probeScript` and the `Check` doc. "Writable" is judged by a DAC-checked create or append, so a user-owned path at mode 0444 (or a 0555 dir) inside a write grant reads as safe. The session can `chmod` it and write: tenter's overview says "Inside the grants the program changes metadata as it changes content", and I confirmed the chmod-then-write under dash. The doc's claim that an unreported path cannot be written does not hold.
4. **MEDIUM · design** · `internal/shuttleengine/tenter.go:115-117`, `guardedPaths` with `dotgit.ProgramPaths`, and the refusal text at `:107`. A missing `config.worktree` in a git dir the session must write, which is this worktree's real layout, is always reported. The way forward ("list each under read_only … or narrow the grant") cannot clear it: tenter drops missing read-only paths, and narrowing the grant stops the session committing. Every tented launch in such a worktree is refused with no way out.
5. **LOW · design** · `internal/tenting/tenting.go` `probeScript`, `rm -f "$f"` unchecked. When a grant allows making a file but not removing one, the `.tenter-probe-<nonce>` file stays in the guarded dir, against the doc's "removes the file it made at once".

Tool calls:
1. Ran `probeScript` under the host's `/bin/sh` in the throwaway repo `.scratch/gitcheck-code-correctness`, on a dangling link and a 0444 file, then removed the repo. My context showed the script's text but not its behaviour under dash.

Throwaway repositories I created and removed: `.scratch/gitcheck-code-correctness`.
