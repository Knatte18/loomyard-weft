```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I walked every function and branch the diff adds or changes with a concrete input.

**Per function or branch: the case run, and the verdict**

- **`tenting.Confinement.Line`**
  - The zero value returns the line unchanged: correct.
  - `Tenter` set with the line `A=1 claude 'go'` renders `'/t' run -- 'sh' -c 'A=1 claude '\''go'\'''`, which quotes correctly: correct.
  - `ConfigDir` set prefixes the line with a command-scoped `TENTER_CONFIG_DIR='…'`: correct.
- **`tenting.Confinement.Argv`**
  - The zero value returns the program and arguments unchanged: correct.
  - `Tenter` set returns `tenter run -- prog args…`. A nil `args` gives `[run -- prog]`: correct.
- **`tenting.Look`**
  - On non-Linux it returns `""`: correct as code. Callers then misreport the cause; see the second finding.
  - On Linux, a `LookPath` failure returns `""`: correct.
- **`shuttleengine.lineInTenter`**, POSIX dialect:
  - The exit tail is `"; exit"`.
  - The Codex launch line `…; printf … &gt;&gt; ev; exit` has its body wrapped and `; exit` kept outside: correct.
  - An empty line and `exit` alone are returned unchanged: correct.
  - The Claude Cmd ends in `account.wrap`'s `WithEnv` and the ResumeCmd in `OrElse`, so neither can end in `; exit` by coincidence: correct.
  - The pwsh path is never reached, because `Look` returns `""` on Windows: correct.
- **`launchWithTenter`**: switch off, switch on with tenter, and switch on with no tenter (warning logged, launch unchanged) are all correct.
  - In `Open`, the wrap comes before `endSessionLine`. The ResumeCmd `exit` stays `exit`, so `endSessionLine` still drops it: correct.
- **Each launch path**:
  - `Runner.launch`, `relaunchUnderAccount` and `relaunchForReprompt` wrap before `withSessionEnd` / `strandAddSpec`: correct.
  - The engines' account variables (`CLAUDE_CONFIG_DIR`, the TTLs, the env file) are assignments inside the line, so they are set inside the confinement and survive tenter: correct.
- **`gaterun.NewShellChild` (unix)**: `sh -c "TENTER_CONFIG_DIR='d' 'tenter' run -- 'sh' -c '&lt;cmd&gt;'"`, with the zero confinement leaving `&lt;cmd&gt;` unchanged: correct.
- **`gaterun.NewShellChild` (windows)** ignores the confinement, which is never set there: correct.
- **`RunCommand`, `attemptBuild`, `buildInWorktree`, `runCommandStep`** each pass the request's confinement on, and it is resolved before any of them runs: correct.
- **`gateConfinement`**:
  - Switch off returns zero.
  - A load error warns and returns zero.
  - No tenter warns and returns zero.
  - `!inHub` warns and returns zero.
  - A `_tenter-gate` that is missing, or is a file, warns and returns zero.
  - All present returns `{path, dir}`.
  - Every branch is correct, apart from the cause on non-Linux (second finding).
- **`runTest`'s resolve-once guard**:
  - Red-first sets the confinement and copies `request.run` into each tier run, so `runTest` does not resolve it again: correct.
  - `RunGate` (`rungate.go:33`) and the CLI each resolve once per call: correct.
- **`operatorLaunchInTenter`**:
  - A nil location returns the launch unchanged: correct.
  - Switch on with tenter: wrong, see the first finding.
- **`startOperatorSession` with the wrapped launch**: wrong, see the first finding.

**Findings**

1. **BLOCKING · design** — `internal/claudecli/machine.go:313` (`operatorLaunchInTenter`). Under `tenter run`, the operator's session loses the account `lym claude` picked.
   - The account's `CLAUDE_CONFIG_DIR` comes from `launch.Env`. `startOperatorSession` (`machine.go:348–359`) passes it as the environment of the process it starts, and that process is now tenter.
   - tenter gives the program only the names its policy's `env.keep` lists (tenter README §env, lines 342–346). Unless `_tenter/grants.yaml` keeps `CLAUDE_CONFIG_DIR`, `lym claude run`/`login` on account N starts Claude on its default config directory: the wrong account, with no warning.
   - The shuttle path does not have this problem, because claudeengine puts the variable inside the line (`accountenv.go:56–82`).
   - The change description's open risks name the session's `LYM_*` variables but not this one.
   - Fix: carry `launch.Env` inside the confined argv, as `tenter run -- env NAME=VALUE … &lt;claude&gt; &lt;args&gt;` (`Argv` taking the env). An empty value needs an unset inside, such as `env -u NAME`.
2. **LOW · design** — `internal/gatecli/tenting.go:466`, `internal/claudecli/machine.go:310`, `internal/shuttleengine/tenter.go:831`. On a non-Linux host with the switch on, all three warnings say "no tenter is on PATH".
   - `tenting.Look` returns `""` off Linux (`internal/tenting/tenting.go:1025–1028`), so the warning names the wrong cause when tenter is installed.
   - The cause should say that tenter runs on Linux alone.
3. **LOW · design** — `internal/gaterun/command.go:101` (`RunCommand` under a confinement). When tenter itself refuses, the gate reports a failed tier instead of a refusal.
   - A tenter refusal is, for example, a malformed `_tenter-gate/grants.yaml`, or namespaces the host does not allow. tenter exits 125 (its usage/refusal status) after the shell started, so `outcome.Started` is true.
   - The tier is reported as failing with exit 125. The caller gets no refusal naming tenter or the gate policy, and no way forward.
   - Evidence: `attempt.go`/`RunCommand` set the refusal only when `!outcome.Started`; tenter's exit statuses are in its `cli/doc.go`.

No throwaway repositories were created.

Tool calls:
1. `claudecli/machine.go:344–380` (`startOperatorSession`), the callers of `runTest`, and `verifyrun.ShellFor`: to see how the operator launch's env reaches the process tenter now wraps, whether a call resolves the confinement more than once, and which shell the gate uses. My context held none of these.
2. How claudeengine composes its Cmd and ResumeCmd lines: to check whether a line can end in the exit tail by coincidence, and whether the account env sits inside the line. My context held none of it.
