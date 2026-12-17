---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/shuttleengine/tenter.go:148
    summary: "At shim, code lym runs from a shim session (gate tiers, build steps, card verify lines, drift steps, the dev deploy) keeps the git shim first on PATH and the three shim variables, which PATTERN-tent-git-writes forbids."
    fix: "Add to internal/tenting/gitshim.go an exported helper that takes a NAME=value environment list and returns it without GitShimDirEnv, WorktreeEnv and CodeStoreEnv and with PATH passed through StripGitShimDirs(value, root), where root is GitShimRoot's answer or empty when that fails. Apply it to the environment of every code run that a zero Confinement leaves as inherited: in gateEnv (internal/gatecli/run.go:980), which serves the gate tiers and, through internal/gatecli/worktreebuild.go:82, the worktree build; in environ of internal/driftengine/steprun.go:137; in deployDevBin (internal/hardencli/cli.go), by setting cmd.Env also when confinement.ConfigDir is empty; and in runAndRecord's env (internal/verifytree/verify.go:498). A start inside tenter sets these variables and PATH again through Confinement.Env, so the strip changes nothing there. Add one regression assertion to an existing test of gateEnv or of the gate's child environment, with a shim directory on PATH and the three variables set. Unverified: whether PATTERN-leaf-packages lets verifytree import tenting; the environment internal/gatecli/build.go:131 and the red-first checkout build from; and the language rename checks that run through internal/hubgeom/coderun.go. Read those before the edit, and cover each that inherits os.Environ."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/dobbyprime.go:115
    summary: "At shim nothing keeps creel's daemon up: the dobby starts it only at on and the shim's broker client starts none, so git add, commit and reset fail at their retry cap while no daemon answers, with a message promising a dobby start that never comes."
    fix: "In ensureCreelWhileTenting, start the daemon for both shuttleengine.TentingOn and shuttleengine.TentingShim, and return nil only for the other states. Update its doc comment, primeTick's doc comment, the tick sentence at internal/beamcli/doc.go:333, the last bullet of the section Creel's client retry in pattern/PATTERN-strand-broker.md and the text in Client.Broker (internal/creelengine/brokercall.go:46) to say the dobby starts the daemon while shuttle.tenting is on or shim. Extend the existing tick assertions of internal/beamcli/dobbydeps_integration_test.go (around line 441) with the shim value instead of adding a test. Unverified: whether a test asserts the old brokercall text."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/tentingrestart.go#restartOnTentingChange
    summary: "A switch from on to shim ends the running session's process before the host git check, so a missing, unapproved or timed-out policy check ends the run instead of leaving the session running."
    fix: "Before restartOnTentingChange calls relaunchUnderAccount for a tented session whose new state is TentingShim and whose record does not set OutsideTenter, run the check shimWrapper makes (shimWrapper with run.runner.cfg, worktreeRoot, the path r.tenter.look answers and r.tenter; skip it when look answers empty). On an error stop nothing, log it through watch.refusals and send one notice per episode, as tenterAcceptsRestart does, with wording that names the restart out of tenter. The branch `if !want || tented` now recovers watch.refusals and clears refusalNoticed on every check, so exclude this case from it, or the notice repeats every tentingCheckEvery. Make the same check in Runner.TentingChanged and return its error, since its doc promises that nothing is stopped for a refusal. Update both doc comments and the paragraph on restarts in internal/shuttleengine/doc.go. Add one row to TestWait_UsageLimitSwitchRelaunchesInTheRun beside the row ATentingSwitchTurnedOnOverARefusingTenterKeepsTheSessionRunningAndNoticesItOnce."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/tentingstate.go:30
    summary: "A hub file that spells the switch on, yes, off or no loaded while the field was a bool and now fails the whole shuttle config load, and no reinterpretation or note covers it."
    fix: "In TentingSwitch.UnmarshalYAML, decode the scalar into a bool before the refusal: call node.Decode on a bool variable for every scalar whose value is not shim, and map success to TentingSwitchOn or TentingSwitchOff. yaml.v3 decodes y, yes, on, n, no and off into a typed bool, so every file that loaded before loads again with the same meaning. Keep the refusal for any other value. In TestLoadConfig_TentingOnlyFromTheHubDefault, change the refused row's value from on to a word that is no boolean, such as tent, with the expected text to match, and add a row where `tenting: on` reads as TentingSwitchOn. Unverified: that the changed row still fails once the refusal is broken. In _lym/landing/summary.md, change the Tests line that says `on` is refused."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-gitrepo-client-boundary.md:3
    summary: "The rule documents still say the shim runs its hooks only inside a tent and that only a tented start is refused for the host git policy, one of them against a bullet this diff edited in the same file."
    fix: "In pattern/PATTERN-gitrepo-client-boundary.md line 3, say the agent's git shim runs the commit hooks in the session, inside its tent where it has one. In PATTERN.md's PATTERN-gitrepo-client-boundary entry, change `(tent shim: agent git, hooks in-tent)` to `(git shim: agent git, hooks in-session)`. In pattern/PATTERN-tent-git-writes.md, section Routing and the shim's table, change the hooks bullet's `inside the tent` to `in the session, inside its tent where it has one`; in the section The start check, add that a launch or revival at shim in a hub is refused for a missing or unapproved host git policy too, and that the prime gets no shim and no such check. Unverified: whether a test caps the length of a PATTERN.md entry or compares its text with the background file."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:818
    summary: "The overview and the GUI spec still describe a switch of on and off with three states, two bar buttons and a shim for tented sessions alone."
    fix: "In docs/overview.md: at lines 818-824 name four states, adding shim (sessions start outside tenter with the git shim first on PATH, on a kernel that enforces tenter), and name the bar's on, shim and off buttons; at line 416 change `a tented session finds first on PATH` to cover a session started with the shim; at lines 841-844 say the shim directory is also made before a start at shim and goes first on that session's PATH; in the sentence on the host git policy that follows the check-start list, add a launch or revival at shim; at line 1233 change `For a hub with shuttle.tenting on` to on or shim. In docs/design/gui/spec.md lines 85-88, name four states and let on, shim and off each set the switch."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "The door is called two-way and the blast radius shuttle, although the section itself says a hub set to shim stops every older binary from loading the hub's shared shuttle config and starting sessions."
    fix: "In the Merge danger section of _lym/landing/summary.md, set the Door line to one-way and the Blast radius line to hub. The shared config file in the hub's Bolt checkout gains a value that binaries of other machines read and refuse, and that load also serves creel's daemon, the broker, the dobby and the orch. Keep the prose below, and add that a hub must set the switch back to true or false before this change is reverted."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/doc.go:132
    summary: "Go comments outside the changed lines still state three tenting states, or tie the shim, its variables, the required mode and the kernel items to tented sessions alone."
    fix: "Correct each comment: internal/shuttleengine/doc.go:132 (four states: on, shim, off and n/a) and its required-tenter paragraph (a missing lym binary fails a start at shim too); internal/shuttleengine/tenter.go:292 and :592 (required applies while the switch is on or shim); checkHostGit's comment in internal/shuttleengine/tenterreach.go (a session at shim commits through the host's git too); internal/tenting/gitshim.go:20 and internal/tenting/hostgit.go:29 (a session started inside tenter or with the shim carries the variables); internal/shuttleengine/claudeengine/command.go:350 and internal/shuttleengine/claudeengine/doc.go:43 (a session with the git shim); internal/machinesetup/doc.go:17 and internal/machinesetup/items.go:230 (hubs whose switch is on or shim)."
---

### [BLOCKING] Code lym runs at shim keeps the git shim
**Location:** `internal/shuttleengine/tenter.go:148`
**Issue:** `codeRunConfinement` returns the zero `Confinement` for every state but on.
The shim directories are taken off PATH only by `codeRunPath`, which that return skips.
With a zero `Confinement`, `LineWithEnv` returns the line unchanged and the child inherits its caller's environment:
`gateEnv` drops only the strand name, the trace id and the prebuilt entries, and `driftengine/steprun.go:137` passes `os.Environ()`.
A shim agent's `lym gate test` therefore runs the worktree's tests and builds with `git` resolving to the shim.
In the session's code store, such code has its `add` and `commit` sent to the broker and its `stash` or `fetch` refused.
`PATTERN-tent-git-writes` rules that "code lym runs gets a PATH without it".
The package doc and the change description ("None of them gets a shim or a tent at `shim`") claim the same.
Two lenses found this; a broken constraint is BLOCKING, so the higher severity stands.

### [MEDIUM] Nothing keeps creel's daemon up at shim
**Location:** `internal/beamcli/dobbyprime.go:115`
**Issue:** `ensureCreelWhileTenting` returns early unless the state is `TentingOn`.
Its own comment gives the broker as the reason a daemon that exited on a binary replace must come back, and that reason holds at shim.
`BrokerClient` is built with a nil spawn, so the shim starts no daemon.
It retries to its keep-warm cap and fails with text saying the dobby starts the daemon "on its next tick while tenting is on".
The severity stays MEDIUM because any creel verb run outside a tent, the shim session's own included, starts the daemon again.

### [MEDIUM] A switch from on to shim can end a running session
**Location:** `internal/shuttleengine/tentingrestart.go#restartOnTentingChange`
**Issue:** At shim `tentingTenter` answers an empty path, so `want` is false and the check before the stop is skipped.
`relaunchUnderAccount` ends the strand's process through `stopForRelaunch`, and only then does `prepareLaunch` reach `checkHostGit`.
A refusal there goes to `endFailedRelaunch`, which finalizes the run and removes the strand.
A restart into tenter is checked before anything is stopped, and a restart out of tenter had no check that could refuse before this diff.

### [MEDIUM] Boolean spellings that loaded before are refused
**Location:** `internal/shuttleengine/tentingstate.go:30`
**Issue:** yaml.v3 decodes `on`, `yes`, `off`, `no` and their variants into a typed bool, which the field was.
`UnmarshalYAML` takes only a node tagged `!!bool` or the word `shim`, and those spellings are tagged as strings.
A hub file that uses one now fails the whole shuttle config load, so the hub starts no session.
The change description says only that `true` and `false` read as before.

### [MEDIUM] Rule documents still tie the shim to a tent
**Location:** `pattern/PATTERN-gitrepo-client-boundary.md:3`
**Issue:** The opening paragraph says the shim "runs the commit hooks inside the tent", while the bullet this diff edited says the session, inside its tent where it has one.
`PATTERN.md`'s entry says "hooks in-tent".
`PATTERN-tent-git-writes` repeats it in its routing section, and its start check names only a tented launch or revival for the host git policy refusal.

### [MEDIUM] Overview and GUI spec describe the old switch
**Location:** `docs/overview.md:818`
**Issue:** The overview says "Tenting has three states" and that the bar shows "an `on` and an `off` button".
It describes the shim, its directory and the host git policy refusal for tented sessions alone, and the kernel items for a hub with the switch on.
`docs/design/gui/spec.md:85` still has three states, with `on` and `off` as the only values a click sets.

### [MEDIUM] Merge danger understates the change
**Location:** `_lym/landing/summary.md#Merge danger`
**Issue:** The section calls the door two-way.
Its own prose says a binary built before this change fails to load the shuttle config of a hub set to `shim` and starts no session there.
That config is shared by every machine of the hub, so the diff changes a format another binary reads.
The load also serves creel's tenting seam, the broker, the dobby and the orch, so `shuttle` names less than the change can break.

### [LOW] Go comments state the old states or scope
**Location:** `internal/shuttleengine/doc.go:132`
**Issue:** The package doc says "Tenting has three states, which Config.TentingState answers: on, off and n/a", and the diff adds a fourth.
Other comments tie the shim's variables, the PATH prepend, the required mode, the host git check or the kernel items to a tented session or to the switch on.

## Focus entries

- **Forwarded write end to end:** placement, `gitCallerScope` and the host git read neither the switch nor the tent mark, and reed keeps an identity record per strand whatever the switch says.
  The one step that requires on is the daemon's upkeep, F2.
- **Code that reads the shim's marks as a tent:** `InCodeStore` and `tentOwnPair` also require `tenting.Inside()`, and the Claude env file keys on the shim variable, as it should.
  Code lym runs is the defect, F1.
- **Fabric verbs under the shim:** not a defect. lym's git goes through `gitexec.RealGit`, which skips shim directories.
- **Transitions:** off to shim and shim to off take effect at the next launch or revival, as documented, and `Open` passes `outside` false because its spec has no such field.
  On to shim is F3.
- **`Unwrap`:** not a defect. It reads back what `ShimLine` and `Line` write, and a tenter start opens with the binary's path, never with `'env'`.
- **Stale statements:** F5, F6 and F8.

## Rejected

- Daemon upkeep as a separate `scope` finding from the code-scope lens: the same defect as F2, merged there.
- Code runs at MEDIUM from the code-correctness lens: the same defect as F1, merged there at the severity a broken constraint takes.
