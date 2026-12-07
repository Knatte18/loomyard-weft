```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes.

**Per function or branch**

- **`farmBar` BarNone arm, toolchain read fails (`toolchainErr` = "no interpreter", Python, build `uv venv .venv`).** It returns the composed cause with `printed=true`, and `placeRun` records it and prints it. Correct.
- **`farmBar` BarNone arm, toolchain read succeeds.** It falls through to `dependencyCause()` with `printed=false`, which is the old behaviour. Correct.
- **`farmBar` BarNone arm, `e.ctx` cancelled during the read.** `CallerToolchain` fails with an exec kill or cancel error. `toolchainOnce` caches it, and the call prints and records "toolchain cannot be read … way forward: make the .venv …". Before the diff, a Python hub reached the same error through `readLockedPackages` → `dependencyCause` and printed it only when the call asked for the farm. Now the cancelled call gets an unconditional line with a wrong way forward. Minor (finding 3).
- **`farmBar` BarNone arm on a Go hub whose `go` on `PATH` fails.** Before, Go's `localCause` never read the toolchain, so the run went to weighing. `runFarmAttempt` then fell back with "this machine's toolchain for the worktree is unknown" (`internal/gatecli/farmattempt.go:520-521`). Now it stays at placement, printed, with "put go on the PATH". The fallback is the same; only where it happens and the text change. Correct.
- **Earlier bars (host local, farm off, no farm language and the rest) with an unreadable toolchain.** They return before `worktreeToolchain` runs, so nothing is printed. That matches the code, not the docs; the handler or affected-set lens owns that.
- **`UnreadToolchainCause` with a language absent from the table.** `CallerToolchain` had already failed with `hubLanguageOf`'s error, and the generic "make this machine's toolchain readable in X" follows. Correct.
- **`uvPythonToolchain.wayForward`, build empty.** Gives "make the .venv of X with `uv venv` from …". Correct as text.
- **`uvPythonToolchain.wayForward`, build set, failure "interpreter is no uv-managed CPython" (an existing `.venv` from a system CPython).** This way forward is wrong (finding 1).
- **`uvPythonToolchain.wayForward`, build set with `gate.build` `dir` set.** "running the hub's build step there" sends the user to the worktree root, but the step runs in its `Dir`, with its `Env`, and neither is printed (finding 2).
- **`dotnetSDKToolchain`, `goEnvToolchain` and `nodeDistToolchain.wayForward` with a worktree phrase and an empty build.** Correct. `nodeDistWayForward` lost its "way forward:" prefix, and `UnreadToolchainCause` adds it once.
- **Node and `uvInstallOf` errors with the way forward removed.** Every consumer of `CallerToolchain` now wraps the error with `UnreadToolchainCause`:
  - `farmBar`
  - `anchorToolchainLine`
  - the listener's own and extra warnings
  - `ToolchainCause`'s anchor branch, which builds its own way forward

  Two consumers do not:
  - The `runFarmAttempt` fallback at `farmattempt.go:521`. Through `e.worktreeToolchain` it is now unreachable, because the cached error bars the run at placement first.
  - `readLockedPackages` (`uvlock.go:195-197`) is reached only after a successful read, through the same cache.

  The listener's recheck at `farm.go:163` logs the bare error at Debug, as before. No consumer the user sees has lost its way forward. Correct.
- **`farmExtraToolchains` with a bare `dir` and an empty build.** For a Python extra this gives "make the .venv of /anchor with `uv venv` …". The hub's build is left out on purpose. Acceptable.
- **`State.ToolchainCause` with nothing provisioned, Python, build set.** It names the build step. Correct.
- **`worktreeTree.Toolchain` passing `t.build`.** `runFarm` sets `build` from `e.cfg.Build.Command`. Correct.
- **`anchorToolchainLine` with no farm language.** Returns "". Correct.
- **`anchorToolchainLine` when the read succeeds.** Returns "", and the JSON key `toolchain_unread` is "". Correct.
- **`anchorToolchainLine` when the read fails and a listener already running from before still provisions a toolchain it read when it started.** The line says "The farm is provisioned with no python toolchain", which is false for that listener (finding 4).
- **`anchorToolchainLine` and `PATH`.** It reads with the pair shell's `PATH` and environment, but the listener reads with the environment of the gate call that spawned it. Each can disagree with the other (also finding 4).
- **`runFarmPair` output join with an empty `toolchainUnread`.** It prints the three lines and a blank line, as before. Correct.

**Findings**

1. **MEDIUM / design, `internal/farmlisten/language.go:101-107` (`uvPythonToolchain.wayForward`).** When the read fails because the `.venv`'s interpreter is no uv-managed CPython, the printed way forward tells the user to re-run the hub's build step. The build step need not fix it. The documented build command starts with `uv venv --relocatable --allow-existing .venv` (`docs/python-hub.md:57`). uv's default interpreter preference takes a system CPython that satisfies the request when no managed install exists, so re-running it can rebuild the `.venv` from the same system CPython. The way forward needs a `uv python install` first, or an explicit managed `--python`. Evidence:
   - `uvInstallOf`'s error at `language.go:88-89` no longer carries its own way forward.
   - The test asserts this text: `internal/farmlisten/state_test.go:114`.
   - The uv default comes from uv's documented interpreter discovery. `uv venv --help` did not show that option, so I did not check it locally.
2. **LOW / design, `internal/farmlisten/language.go:106`.** "by running the hub's build step there: `&lt;command&gt;`" prints only `gate.build`'s `Command`. `BuildStep` also has `Dir` (relative to the worktree root) and `Env` (`internal/gatecli/../gateslot/config.go:169-172`). On a hub that sets either, running the printed command in the worktree runs it in the wrong directory or without its environment.
3. **LOW / design, `internal/gatecli/farmroute.go:181-183`.** A cancelled call gets this line printed and recorded with a `.venv` way forward. `e.ctx` cancelled during the first `worktreeToolchain` read caches an exec-kill or context error (`farmchoice.go:284-286`). `farmBar` then returns it with `printed=true`, so `placeRun` prints "toolchain cannot be read … way forward: make the .venv …" and records it as the placement cause, though nothing is wrong with the toolchain. Fix: check `e.ctx.Err()` before treating the read error as the bar.
4. **LOW / design, `internal/gatecli/pair.go:251-262` (`anchorToolchainLine`).** The read runs in pair's own process with pair's `PATH`, not the environment the listener started with, and it ignores the listener's state record. So the line "The farm is provisioned with no %s toolchain" can be false:
   - A listener that read a toolchain when it started, with the `.venv` removed or `PATH` changed since, still provisions that toolchain.
   - The line can stay silent when the listener read none under a gate call's different `PATH`.

   The line's cause and fix hold. Its claim about the provision does not hold in these cases.

**Tool calls (1)**

- I ran `uv venv --help`, `farmattempt.go:510-530` and `uvlock.go` `readLockedPackages`. I needed uv's interpreter options for finding 1, the attempt's handling of a toolchain error for the BarNone trace, and the uv.lock read's use of the toolchain error to confirm the old consumer. My context had none of the three.

I created no throwaway repository.
