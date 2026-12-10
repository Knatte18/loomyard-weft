# Share one _tenter/ policy in Bolt and restart sessions on tenting change

With `shuttle.tenting` on, every LLM session a hub starts now reads one tenter policy, `_tenter/` in the hub's Bolt checkout.
The orch's session and `lym claude run`/`login` read it too.
Before this change sessions got no `TENTER_CONFIG_DIR`, so tenter fell back to whatever `_tenter/` it found from the session's start directory.
The policy now follows the hub to other machines through Bolt's git, and a `_tenter/` in a code repository is ignored in a hub.
A change of `shuttle.tenting` now also reaches sessions that are already running, instead of only sessions started after it.

## What changes

- **One config directory.**
  `tenting.ForAgent` sets the confinement's config directory to `<bolt>/_tenter` (`lymdirs.TenterConfigDirName`) for every agent.
  No worktree, task or role gets its own.
  Outside a hub (empty Bolt dir) tenter still finds its own config directory.
  The gate's `_tenter-gate/` wrapping is unchanged.
- **Machine-specific placeholders.**
  The worktree root, the Bolt checkout and the git common directory of each differ between machines.
  lym passes them as `tenter run --set name=value` for the placeholders `worktree`, `bolt`, `git_common_dir` and `bolt_git_common_dir`.
  It passes each one only when the policy's `grants.yaml` declares it under `placeholders`.
  A value fills a slot the policy names and grants nothing of its own.
  `tenting.DeclaredPlaceholders` reads only that section and leaves all other validation to tenter;
  `pattern/PATTERN-sole-parsers.md` lists it as the sole parser of that section.
- **A check start before each launch.**
  `Confinement.Check` runs tenter once with an empty shell line (`:`) from the pane's directory, with a 30-second timeout.
  It does this before every launch and relaunch in `shuttleengine` and before `lym claude`'s operator session.
  - Exit status 125 is a refusal, for example a policy not yet approved with `tenter approve`, or a layer that was enforced at approval and is missing now.
    The launch fails with an error that gives `TENTER_CONFIG_DIR=<dir> tenter approve`, run from outside tenter, as the way forward.
    So a pull that changes `_tenter/` stops the next launch until the operator approves the policy.
  - A start that goes on with a `tenter: not enforced: …` line is logged at Warn and sent to the run's parent through the runner's notifier.
    The new `@lym_warn` pane option shows the missing layer names on the strand's status bar button.
    The strand record stores the warning as `Strand.Warning`, and each relaunch sets it from that launch's own check, or clears it.
  - The check removes any inherited `TENTER_CONFIG_DIR` from its environment, so it tests the directory lym passes.
- **Restart on a switch change.**
  The switch is now read again from the config layers at each launch (`Config.tentingNow`).
  The run record keeps `Tented`, which says whether the session's latest launch ran inside tenter.
  - A waiting run (`Run.restartOnTentingChange`, called from `Wait`) compares `Tented` with the switch at most once every 30 seconds.
    When they differ and the session is idle, it resumes the session in its strand under the new value.
    The restarted session's first turn says that nothing else changed.
    Runs under a pause or at a gated boundary are skipped.
    Sessions with no recorded session id, or on an engine that cannot resume, are logged once and never restarted.
  - The orch's watcher compares the orch's session through `Session.TentingChanged` every 30 seconds while the orch is idle.
    When they differ it restarts the session through `OrchRestart.Resume`.
    It checks no pause, and a refusal from tenter is only logged, once per episode, with no notice sent.
  - A restart into tenter first runs the check start, before anything is stopped.
    If tenter refuses, the session keeps running as it is and the comparison repeats.
    A waiting run logs the refusal and sends it to the parent once per episode.

Smaller moves: `checkResume` moves from `run.go` to `crashresume.go`, `strandAddSpec` from `run.go` to `reed.go`, `heldTurnEnd` from `wait.go` to `hold.go`, and `creelFailed` from `watcher.go` to `creel.go`.
`prepareLaunch` gathers code that was repeated across launch paths.
`docs/overview.md`, the package docs and the `tenting` key's comment in `template.yaml` describe the new behaviour.

## Design decisions

- lym only reads `_tenter/`; it never writes it.
  The operator edits, commits and approves the policy from outside tenter, and no lym verb or program writes it.
  The approval checks a changed policy, so lym adds no approval logic of its own; it reports tenter's refusal and names the command that clears it.
- The closed area still builds its rules from the machine-local `area-<hub key>.grants.yaml`, and `internal/areaengine` is unchanged.
  Moving the hub-wide grants into `_tenter/` is the operator's own edit of that directory.
  Whether the closed area should read its hub-wide grants from Bolt is left as follow-up work.
- lym does not detect a `_tenter/` change at the Bolt pull itself.
  The next launch's or restart's check start catches it and stops with `tenter approve` as the way forward.
  Running sessions keep the policy approved when they started.
  Detection at the pull is left as follow-up work.

## Check by hand

- With a real `tenter` on PATH and `shuttle.tenting` on, start a hub session and confirm the following.
  The unit tests replace tenter with stubs.
  - It runs with `TENTER_CONFIG_DIR=<bolt>/_tenter` and the `--set` values its `grants.yaml` declares.
  - An unapproved policy fails the launch with the approve line.
  - A kernel that is missing a layer shows `⚠tenter lacks …` on the strand's button.
- Confirm that tenter's refusal status (125) and its `tenter: not enforced: ` stderr prefix match what `internal/tenting` parses.
  A mismatch would turn every refusal into a refusal with a "shell exited" message, or drop the missing-layer warning.
- Flip `shuttle.tenting` while a task run and the orch are idle, and confirm both resume inside or outside tenter within about 30 seconds.
  Confirm that a session in the middle of a turn waits for the turn to end.

## Merge danger

**Door:** two-way
**Blast radius:** sessions

A mistake reaches every LLM session launch with `shuttle.tenting` on.
That covers shuttle's launches and relaunches, the orch watcher's idle restart, and reed's status bar button.
It also covers `lym claude run`/`login`, which now refuse to start when the policy cannot be resolved.
