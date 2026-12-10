```yaml
lens: fix-proposal
outcome: reported
```

Fix-proposal lens: I challenged each fix made as the review proposed it (F1, F4, F5, F6, F7, F8, F9). I found one problem, in F1.

**MEDIUM: F1 changes how the `claude` binary is found.**
- **Changed text:** `internal/tenting/tenting.go` `Confinement.Argv` now returns `run -- env [-u NAME]... NAME=VALUE... &lt;program&gt; &lt;args&gt;`. `internal/claudecli/machine.go` passes `launch.Env` into it.
- **Before the fix:** tenter received `run -- &lt;program&gt;` and looked the program up on its own PATH, the operator's host PATH (tenter README "Running a program", step 4).
- **After the fix:** tenter looks up only `env`. `env` then looks up `&lt;program&gt;` on the PATH inside the confinement, which holds only the names the policy keeps (README §env: "It holds nothing else").
- **Why that matters:** `OperatorLaunch.Binary` is a bare name by default. `claudeBinary` in `internal/shuttleengine/claudeengine/command.go:86-91` returns `"claude"` unless `claude.binary` is set, and `accountregistry.go:326` passes it through unchanged.
- **Concrete case:** the worktree's `_tenter/grants.yaml` does not keep `PATH`, and claude is installed in `~/.local/bin`. `env` falls back to the default path `/bin:/usr/bin`, cannot find claude and exits 127. Before the fix the same session started.
- **Mitigating point:** shuttle sessions already run `sh -c 'claude …'` inside the confinement, so they already depend on a kept PATH. The new behaviour matches them but is a regression for the operator path.
- **Doc gap:** the added `internal/claudecli/doc.go` line says the policy must let the session run `env`. It does not say that the binary is now looked up on the PATH inside the confinement.
- **Possible remedy:** resolve `launch.Binary` with `exec.LookPath` on the host before calling `Argv`, or state the kept-PATH requirement in that doc line.

**The other fixes hold:**
- **F1, env contents:** `launch.Env` holds only `CLAUDE_CONFIG_DIR` (`accountregistry.go:326`), so putting it in argv exposes no secret. An empty value becomes `-u`, which matches how `startOperatorSession` treats an empty value.
- **F4, F5, F6, F8 and F9:** I could not build a case where the proposed change is wrong. F8's `hub` value passed `lym loom validate-description`.
- **F7:** `Absence` reports Linux-with-no-tenter correctly. The injected `findTenter` in shuttle never reaches production.

Tool calls beyond my context:
1. Grep for `OperatorLaunch` and its `Env` in shuttleengine: I had not seen what the operator launch's Env contains.
2. Read `accountregistry.go:295-326`: to see where `OperatorLaunch.Binary` comes from.
3. Read `claudeengine/command.go:80-100`: to see whether `claudeBinary` returns an absolute path or a bare name.

I created no throwaway repositories.
