---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/tenting.go#codeRunConfinement
    summary: The gate resolves its confinement for location.WorktreePath(), but a plain worktree's call and every red-first base checkout run their tier commands and build steps in another tree, so the worktree placeholder and the check start name the wrong root.
    fix: "Give gatecli's codeRunConfinement and resolveConfinement a root parameter and pass it to shuttleengine.CodeRunConfinement in place of location.WorktreePath(). In runTest (internal/gatecli/run.go:126) pass the local root computed at run.go:88-91, which is plainRoot when set; in runRedFirst (redfirst.go:184) pass location.WorktreePath(), and in gatecli/cardverify.go:137 keep t.location.WorktreePath(). For the red-first base checkout, resolve a second confinement with shuttleengine.CodeRunConfinement(configDirs(location, inHub), dir) once the checkout directory from lymtemp.MkdirTemp (redfirstcheckout.go:137) exists, and hand that one to gaterun.NewShellChild at redfirstcheckout.go:314 and to the base checkout's tier runs in place of c.request.run.confinement. Unverified: whether dotgit.Read resolves a git common directory for the red-first temp checkout, which tenting.ForAgent needs when the policy declares git_common_dir; I did not read how that checkout is made past line 137."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/tenting/tenting.go#Line
    summary: The variables lym itself sets for a wrapped child sit on the outer shell, and tenter passes on only the names its policy keeps, so a raw Verify line loses LYM_GATE_SLOT and the GOFLAGS bound, a drift step loses its configured env and inherited slot, and a rename check loses its env-module variables and the .NET build-server switches.
    fix: "Add an env map to the shell-line form, the way Confinement.Argv already takes one: inside tenter, run the inner shell through `env`, removals first, then NAME=value assignments, then `sh -c <line>`, and leave the zero Confinement returning line unchanged. Have each caller pass the variables lym sets for the child as that map, not only on cmd.Env: cardverify's runLine passes the entries gateslot.HolderEnv adds (InheritEnv and GOFLAGS); driftengine.runStep passes renderEnv(run.Step.Env), InheritEnv for an inherited slot, and HolderEnv's entries; languageconfig.RenameCheckRunnerWithEnv passes the vars entries and proc.BuildServerOffEnv. Update the RenameCheckRunnerWithEnv doc so the build-server sentence holds inside tenter, and drop the sentence in internal/shuttleengine/doc.go that says a variable such code needs must be one the policy keeps, for the variables lym sets itself."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: The change description calls the door two-way and the blast radius gate, but the diff changes what shuttle.tenting means (a missing tenter now refuses, and the gate reads _tenter/ in place of _tenter-gate/), and a wrong change breaks drift, card verify, the record-batch re-run, rename checks and the hardener's deploy as well as the gate.
    fix: "In _lym/landing/summary.md's ## Merge danger section, set the line to `**Door:** one-way`, since the diff changes what the shuttle.tenting setting means, and set `**Blast radius:** runs`, one word covering the gate, drift, card verify, rename checks and the hardener deploy that the diff can break."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/driftengine/capture.go#RunCapture
    summary: RunCapture moves the live baseline to a numbered backup and writes a running record before runStep calls Confine, so a missing or refusing tenter fails the capture with the baseline already moved aside.
    fix: "In RunCapture, when req.Confine is not nil, call it once right after the capture lock is held and before WriteCapture and backUpBaseline. On error, return the same stepRefusal confineCommand builds, with the text drift: the <site> command cannot start: <err>, without calling failCapture. On success, set run.Confine to a func that returns the resolved Confinement, so runStep starts no second check."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/tenter.go#CodeRunConfinement
    summary: When the shuttle config cannot be read, CodeRunConfinement's error names no way forward, so the gate's refusal reads only shuttle read shuttle.tenting, the cause, then re-run the same command.
    fix: "In CodeRunConfinement, append a way forward to the LoadConfig error, e.g. fmt.Errorf(\"shuttle: read %s: %w; way forward: fix the config file the error names\", keyName(TentingKey), err), so every caller's refusal carries one."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: internal/languageconfig/renamecheck.go#RenameCheckRunnerWithEnv
    summary: A tenter failure in a rename check reaches websterengine.CheckRenameTooling wrapped as ErrRenameToolUnrunnable, so the refusal blames the rename tool and ends with the way forward make the rename tool run on this machine, which does not apply.
    fix: "Add an exported sentinel in languageconfig, ErrRenameCheckUnconfined, and wrap the confine error with it in RenameCheckRunnerWithEnv. In CheckRenameTools, return an error matching that sentinel unwrapped by ErrRenameToolUnrunnable. In websterengine.CheckRenameTooling (renametooling.go:49-52), when errors.Is(err, languageconfig.ErrRenameCheckUnconfined), return fmt.Errorf(\"%w: %w (symbol pair %s -> %s on card %s)\", ErrRenameToolMissing, err, ...) without the rename-tool way forward, so the tenter error's own way forward closes the message."
  - id: F7
    severity: LOW
    class: decision
    origin: handler
    location: internal/shuttleengine/tenter.go#codeRunConfinement
    summary: On a machine where tenter's check reports the namespaces layer not enforced, a wrapped command's timeout or cancel kills only the outer shell's process group; tenter starts the program in a group of its own and kills it only when the program ends, so a timed-out drift step, Verify line or rename check keeps running.
    fix: "Choose one. (a) Accept: state in the CodeRunConfinement doc and in internal/shuttleengine/doc.go that without the namespaces layer a timeout or cancel leaves the wrapped program's group running. (b) Refuse: in codeRunConfinement, return an error with a way forward when tenting.LayerNames(report.NotEnforced) holds namespaces, so no wrapped command runs where lym cannot end its tree. Evidence: tenter cli/child_linux.go:174 starts the program with Setpgid and kills its group only on SIGCHLD with WithoutNamespaces (lines 189-194); proc's killTreePlatform (tied_linux.go:60) kills by the outer PGID."
  - id: F8
    severity: LOW
    class: design
    origin: handler
    location: internal/hardencli/cli_integration_test.go:37
    summary: No test fails if a wiring drops the confinement or runs on past a resolver error at the gate's refusal (run.go:126, redfirst.go:184) or the hardener's Deploy closure; the integration stub ignores the confinement it is handed, and the loomcli wiring test checks only that the webster reader is non-nil.
    fix: "Add one non-parallel test in internal/hardencli, naming t.Setenv as why it is not parallel, that sets shuttle.tenting true in the copied hub's shuttle config, sets PATH to a directory with no tenter, runs lym harden sandbox new, and asserts the call fails with the text way forward: install tenter on PATH on Linux, or turn shuttle.tenting off, and that the Deploy stub never ran. Unverified: whether TestSandboxVerbs' hubforge fixture lets a test write the shuttle config layer, and whether the deploy step is reached on a fresh copy; I did not read hubforge."
---

Round 1 reviewed `git diff 52303396806602cae98b826158b7e8020164a947..HEAD`, commits 11c7d1205 and 53bae72b9, against the Goal in the decision record.
Every Goal point is built: gate tiers and build steps, raw Verify lines at card-verify and the record-batch re-run, drift capture and compare, the hardener's dev deploy and the rename checks all resolve their confinement through `shuttleengine.CodeRunConfinement`.
Each refuses when the resolver fails and never falls back to running unconfined.
`_tenter-gate/` and its constant are gone.
The findings are defects in how the wrap behaves, not missing scope, and none blocks.

### [MEDIUM] Gate confinement names the wrong root for plain worktrees and red-first base checkouts

**Location:** `internal/gatecli/tenting.go#codeRunConfinement`

**Issue:** `codeRunConfinement` always passes `location.WorktreePath()`.
A plain worktree's call runs its tiers under `plainRoot` (`run.go:88-91`), and red-first's base checkout runs its build step in `lymtemp.MkdirTemp("red-first-")` (`redfirstcheckout.go:137`, `:314-315`).
`tenting.ForAgent` fills the `worktree` placeholder with the path it is given (`tenting.go:133-135`), so a policy that grants `${worktree}` grants the hub's worktree and not the tree the commands write.
The removed `_tenter-gate` wrap passed no placeholders, so this is new with the diff.

### [MEDIUM] Variables lym sets for a wrapped child never reach it

**Location:** `internal/tenting/tenting.go#Line`

**Issue:** `steprun.go:139-145`, `cardverify/runner.go:112` and `renamecheck.go:59-63` set variables on the outer shell's `cmd.Env`.
tenter's README (lines 526-530) says the program holds only the names under `keep` that tenter's own environment sets.
Unless the shared `_tenter/` policy keeps them, a raw line like `cd x && lym gate test --wait ./y` loses `LYM_GATE_SLOT`, and its nested gate waits for a second slot while the line holds the first.
A drift step's configured `env` is dropped too.
A .NET rename check leaves a build server behind, which contradicts the `RenameCheckRunnerWithEnv` doc.
`Confinement.Argv` already sets variables inside tenter through `env`; the shell-line form has no counterpart.

### [MEDIUM] Merge danger understates the change

**Location:** `_lym/landing/summary.md#Merge danger`

**Issue:** The diff changes what `shuttle.tenting` means.
With it on and no tenter, gate calls now refuse where they used to warn and run, and the gate reads the session policy, network grants included, in place of `_tenter-gate/`.
The rubric counts a config-meaning change as a finding against a `two-way` call.
The blast radius `gate` leaves out drift, card verify, the record-batch re-run, rename checks and the hardener deploy.

### [LOW] A failed tenter check in a drift capture moves the baseline aside first

**Location:** `internal/driftengine/capture.go#RunCapture`

**Issue:** `backUpBaseline` (`capture.go:130`) and `WriteCapture` run before `runStep` (`:145`), and `runStep` calls `confineCommand`.
A missing or refusing tenter can be known before any change, yet the refusal goes through `failCapture` with the live baseline already moved.

### [LOW] Config read error carries no way forward

**Location:** `internal/shuttleengine/tenter.go#CodeRunConfinement`

**Issue:** The `LoadConfig` error branch (`tenter.go:37-39`) returns no `way forward:`.
Every other error path of the resolver has one.

### [LOW] Rename-check tenter failure blames the rename tool

**Location:** `internal/languageconfig/renamecheck.go#RenameCheckRunnerWithEnv`

**Issue:** `CheckRenameTools` wraps every runner error as `ErrRenameToolUnrunnable`.
`CheckRenameTooling` (`renametooling.go:49-52`) then closes with "make the rename tool run on this machine", so tenter's own way forward ends up in the middle of the message.

### [LOW] Timeouts do not reach the program's group without tenter's namespaces layer

**Location:** `internal/shuttleengine/tenter.go#codeRunConfinement`

**Issue:** `codeRunConfinement` logs a start that tenter lets go on without some layers, and goes on.
Without a PID namespace, tenter's child puts the program in its own process group (`child_linux.go:174`).
It kills that group only after the program ends.
lym's tied kill signals the outer PGID (`tied_linux.go:60`), and a SIGKILL of tenter cannot be relayed.
With a PID namespace the end of tenter's child ends the namespace, so the enforced case is sound.

### [LOW] No test catches a wiring that drops the confinement

**Location:** `internal/hardencli/cli_integration_test.go:37`

**Issue:** The resolver's decisions are tested (`TestCodeRunConfinement`), and so is each engine's Confine error (cardverify, drift compare, rename check).
Nothing fails if `runTest` ignored `resolveConfinement`'s refusal, or if the hardener's Deploy closure passed the zero confinement: the stub takes `tenting.Confinement` and drops it.
The `wiring_test.go` change checks only that the webster reader is non-nil.

## Answers to the focus questions

- **Environment across the tenter boundary:** settled under F2.
  A nested `lym gate test` inside a raw line or drift step loses `LYM_GATE_SLOT` unless the policy keeps it, and takes a slot of its own.
  The gate's own tier env (`step.env`, `gateEnv`) has the same shape, and the gate already had it under `_tenter-gate/` before this diff.
- **Nested starts:** an agent session that runs inside tenter and calls `lym gate test` now makes a nested check start, and refuses if it fails.
  tenter supports a nested `tenter run` (README line 278: a nested run reads the config directory and the approval store).
  `Confinement.Check` strips an inherited `TENTER_CONFIG_DIR` and sets the hub's, so a nested check names the same policy.
  The remaining risk is a `tenter` binary that the policy's PATH does not reach, which now refuses where the old code warned and ran.
  I could not settle this without a policy on this machine: no tenter is installed and the hub's Bolt checkout holds no `_tenter/`.
  I raise no finding.
- **Policy source with no hub:** outside a hub, `configDirs` returns only the anchor, `BoltDir` is empty, and `tenting.ForAgent` returns no `ConfigDir`.
  tenter then reads `_tenter/` in the start root, inside the worktree.
  tenter refuses a directory nobody approved, so a file an agent writes there cannot supply a policy that runs.
  The removed code warned and ran unconfined outside a hub, so this is stricter.
  The Goal speaks only of the hub's `_tenter/`.
  No finding.
- **Farm runs:** `resolveConfinement` (`run.go:126`) runs before the farm choice (`run.go:224`).
  With the switch on and no tenter, a call that would go to the farm is refused too.
  A farm tier run falls back to this machine when the farm cannot take it (`run.go:412`), so refusing up front keeps the fallback confined.
  Farm runs are still never wrapped.
  No finding.
- **What stays outside tenter:** `IsGateCall` rejects `;`, `&`, `|`, newline, backtick, `$(`, `<` and `>`, needs `lym gate test` as the first three words, and needs `--wait` before any `--`.
  An assignment prefix, a subshell or command substitution, a redirect and a second command each fail it.
  A plain `$VAR` or `${VAR}` passes, but parameter expansion runs no command.
  Both `cardverify.Runner` constructions and all four drift request constructions carry a Confine, and so do both `RenameTooling` constructions.
  The nil-`Run` default (`renametooling.go:46-47`) and the nil Confine of standalone webster run unconfined, and no hub path reaches them.
- **Process handling and directories:** see F7 for kills.
  The scoped-gate root is F1.
  For a drift step or a Verify line run from a subdirectory, the check start from the worktree root names the same `ConfigDir` and placeholder values as the real start, which runs from the command's directory.
  The start root differs only when `ConfigDir` is empty, which happens outside a hub alone.
- **Tests:** see F8.
  `TestRunner` pins a raw line through a stub tenter and a Confine error that fails the line unrun.
  `TestRunCompare`, the rename-check row and `TestCodeRunConfinement` pin their own paths.

## Rejected

- Code-scope's note that a farm-only call is refused with no local tenter: rejected, since the farm falls back to local runs and the Goal keeps farm runs unwrapped, which the code does.
- Code-affected-set finding 1 and code-correctness F6 describe the same defect, merged as F6.
- Code-correctness F2 and F3 describe one mechanism, the env dropped at the tenter boundary, merged as F2.
- A PATTERN-config-layers reinterpretation for `shuttle.tenting`: not raised. The Goal explicitly puts these steps under the switch, a hub's `true` still means "confine", and the meaning shift is recorded under F3's door call instead.
