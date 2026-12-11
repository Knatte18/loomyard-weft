```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: run each function and branch the diff adds or changes on a concrete input, including the failure cases, and report wrong results.

**Functions and branches checked**

- `shuttleengine.codeRunConfinement`
  - Switch off: returns the zero Confinement and makes no check. Correct.
  - Switch on, `find` returns "": error with a way forward. Correct.
  - `ForAgent` with an empty boltDir (no hub): returns `{Tenter}` with no ConfigDir, so tenter reads `_tenter` in the start root, which is the worktree. The handler covers this; no finding under this lens.
  - Check returns `ErrRefused`: error carrying the approve line. Correct.
  - NotEnforced set: logs at Warn and goes on. Correct.
  - Placeholder `worktree` when the code runs somewhere other than `worktreeRoot`: wrong (F1).
- `shuttleengine.checkStart`
  - nil check: falls back to the real one. Correct.
  - Refusal: wording now comes from the `stopped` argument. Correct.
  - Other errors: wrapped as "check the tenter start". This shortens the session launch's old text, which is harmless.
- `gatecli.resolveConfinement` / `codeRunConfinement`
  - Second call: returns "". Correct.
  - Error: returns the verb, the error and ", then re-run the same command". Correct.
  - LoadConfig error: the refusal has no `way forward:` (F5).
  - Plain worktree (`plainRoot` set): wrong root (F1).
  - red-first base checkout: wrong root (F1).
- `cardverify.Runner.confined`
  - nil Confine: the line runs unchanged. Correct.
  - Confine error: returns `failed to start: …` before any slot is taken. Correct.
  - Gate call: Confine is skipped. Correct.
  - Raw line holding a slot: the slot env is lost inside tenter (F2).
- `driftengine.confineCommand` / `runStep`
  - nil Confine: the command runs unchanged. Correct.
  - Confine error in RunCompare: `stepRefusal`, and the slot is released (the test pins this). Correct.
  - Confine error in RunCapture: happens after the baseline backup (F4).
  - Step env, `LYM_GATE_SLOT` and the HolderEnv GOFLAGS: lost inside tenter (F2).
- `hardencli.deployDevBin`
  - Zero confinement: same as before. Correct.
  - Tenter set: `go` resolved through LookPath; if not found it stays a bare name and tenter's exec fails, reported as a deploy error. Correct.
  - ConfigDir is set only on tenter's own environment. Correct.
  - Resolver error in the `sandboxDeps` Deploy closure: deploy fails and nothing runs. Correct.
- `languageconfig.RenameCheckRunnerWithEnv`
  - vars error: returns -1 and the error. Correct.
  - confine error: returns -1 with "resolve the tenter…" and the command does not run (the test pins this). Correct.
  - Confine with tenter set: BuildServerOffEnv and the env-module vars are set on the outer shell only (F3).
  - The surrounding refusal's way forward is misleading (F6).
- `hubgeom.CodeRunConfiner`: reads the config layers and the worktree path on each call. Correct.
- websterengine RecordBatch runner: passes `Geom.CodeRunConfinement`; nil in standalone mode runs unconfined, as documented. Correct.
- `loomcli` / `driftcli` wiring: each request gets a reader. Correct.

**Findings**

**F1 — MEDIUM, design.** `internal/gatecli/tenting.go:28` (`codeRunConfinement`)
- **Summary:** The gate's confinement is always resolved for `location.WorktreePath()`: the check start runs from there and that path fills the `worktree` placeholder. Two kinds of gate call run their tier commands and build steps in a different directory:
  - a call from a plain worktree, where `root = plainRoot`;
  - every `red-first` base checkout, which runs in `lymtemp.MkdirTemp("red-first-")`.
- **Why it breaks:** With a `_tenter/` policy that declares `worktree` and grants `${worktree}`, these commands run outside the granted tree, so writes are refused and those gate calls fail. The old `_tenter-gate` wrap passed no placeholders, so tenter's start root was the command's own directory.
- **Evidence:**
  - `internal/gatecli/run.go:46-51` and `:88-90`: `root = plainRoot`.
  - `internal/gatecli/redfirstcheckout.go:137`: `lymtemp.MkdirTemp("red-first-")`, and `:314`: `NewShellChild` with `c.request.run.confinement`.
  - `internal/tenting/tenting.go:133-135`: the `worktree` value is set from `worktreeRoot`.

**F2 — MEDIUM, design.** `internal/cardverify/runner.go:117` and `internal/driftengine/steprun.go:301`
- **Summary:** `Confinement.Line` wraps only the command, but lym still sets the child's variables on the outer shell. tenter passes on only the names its policy keeps, so all of these are dropped unless the policy keeps them:
  - `gateslot.HolderEnv`'s `LYM_GATE_SLOT` and the GOFLAGS `-p` bound;
  - a drift step's configured `env` (`renderEnv(run.Step.Env)`);
  - the inherited slot.
- **Why it breaks:** A raw Verify line such as `cd x &amp;&amp; lym gate test --wait ./y` holds a slot. Its nested gate no longer sees that it may reuse the slot, so it waits for a second one while the first is held, until the line's timeout. A drift step's configured `env` no longer reaches its command. `Confinement.Argv` already sets variables inside tenter through `env`; the shell-line form has nothing equivalent.
- **Evidence:**
  - `internal/driftengine/steprun.go:139-145`: env built and set on `cmd.Env` of the outer shell.
  - `internal/cardverify/runner.go:112`: `HolderEnv` passed to `execute`.
  - tenter `README.md:526-530`: only kept names reach the program.
  - `internal/tenting/tenting.go:219-247`: Argv's env mechanism.

**F3 — MEDIUM, design.** `internal/languageconfig/renamecheck.go:59-63`
- **Summary:** BuildServerOffEnv (`MSBUILDDISABLENODEREUSE`, `DOTNET_CLI_USE_MSBUILD_SERVER`) and the env-module vars go on the outer shell, and the check's command runs inside tenter.
- **Why it breaks:** Under tenting, a .NET check that builds leaves a build server behind and misses its env-module variables. The function's own doc still says "The .NET build-server switches are set last, so a check that builds leaves no build server behind", which is now false.
- **Evidence:**
  - `internal/languageconfig/renamecheck.go:46-48` and `:59-63`.
  - `internal/proc/buildserver.go:14-17`.

**F4 — LOW, design.** `internal/driftengine/steprun.go:118` (as reached from `RunCapture`)
- **Summary:** The Confine check runs inside `runStep`, which comes after `RunCapture` has taken the slot and capture lock, written a running record and moved the existing baseline to a numbered backup.
- **Why it matters:** A missing or refusing tenter, a likely and fully knowable condition, leaves the live baseline moved aside and a failed capture record. Resolving Confine before `backUpBaseline` would refuse with nothing changed. `missingDirRefusal` sits at the same point, but Confine is a new and more likely way in.
- **Evidence:** `internal/driftengine/capture.go:124-127` (`backUpBaseline`) runs before `:145` (`runStep`), and its error goes to `failCapture`.

**F5 — LOW, design.** `internal/gatecli/tenting.go:21-22`
- **Summary:** When the shuttle config fails to load, the gate refusal reads `gate test: shuttle: read shuttle.tenting: &lt;err&gt;, then re-run the same command`. It has no `way forward:` before the re-run, unlike every other path through `CodeRunConfinement`.
- **Evidence:** `internal/shuttleengine/tenter.go:37-39`.

**F6 — LOW, design.** `internal/websterengine/renametooling.go:49-52`
- **Summary:** A Confine error from the rename runner comes out as `ErrRenameToolMissing`, wrapping `ErrRenameToolUnrunnable` ("the hub's rename tool does not run on this machine"). Its closing way forward says to "make the rename tool run on this machine, or correct language.rename_checks". When the cause is a missing or refusing tenter, that is the wrong step; tenter's own way forward is buried in the middle of the message.
- **Evidence:**
  - `internal/languageconfig/renamecheck.go:63-66`.
  - `internal/languageconfig/renamecheck.go:91-93`: the "did not run to an exit" wrap.

**Tool calls**

1. `internal/driftengine/capture.go:75-140`, a grep for the rename error and nil `Run` in websterengine, and the red-first checkout directory: the manifest had none of RunCapture's ordering, how the rename refusal is handled, or where red-first's checkout lives.
2. `internal/websterengine/renametooling.go:20-80` and `capture.go:140-175`: to confirm how a Confine error turns into a rename refusal and how RunCapture handles a `runStep` error.

I created no throwaway repositories.
