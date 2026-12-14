```yaml
lens: existing-paths
outcome: reported
```

Task: the existing-paths lens over D1–D7. I traced each existing code path that writes or reads the state the record changes.

**Paths traced, per decision**

- D1, "holds a verified release" read against `selfexec.LymBinary` and `selfexec.FarmBinary`:
  - production `tools/deploy` on a machine without the key: **survives** (that machine holds no release).
  - `deploy -dev` into `.dev-bin`: **survives** (a dev listener hashes `.dev-bin` and holds none).
- D3, pin file and refused-serial record: written only by the new verbs. No existing writer found. **Survives.**
- D4, pin, release and update record in the farm install dir:
  - setup script `install -d` and `chown -R`: **survives**.
  - `removeUpdateLeftovers` at each server start: **survives** as long as the release files avoid `FarmUpdatePrefix`. That is a naming point for the plan.
  - `restorePrevious` on a swapped start's failed probe: **breaks**, see F3.
  - `pruneFarmServers` and `serveBootstrap`: **survive**.
- D5, start script:
  - a start script rendered by a new-build hub: **survives**.
  - a start script rendered by a pre-change hub (`renderInstallProgram` rewrites `start-<hub>` on every start), including the gate call's background start at most once a minute: **breaks**, see F1.
  - the script's `for binary in "$server" "$previous"` fallback: **breaks**, see F2.
  - handoff drain on more slots or another handshake version: **survives** (the installed binary runs; no fetch while a server holds the lock).
  - a down-but-connected farm: **survives** (`startFarmOverSSH` counts it as connected and starts nothing).
- D6, receiver install:
  - the `selfexec` watchers (re-exec after two sightings) and the listener's `Replaced` drain: **survive**.
  - the install target beside `selfexec.LymBinary` when the listener runs from `.dev-bin`: **breaks**, see F5.
  - `syncPlugins`, which skips a plugin that is not installed, read by D6's "any hash differs" condition: **breaks**, see F4.
- D7, deploy-triggered listener start through `startFarmListener`: **breaks**, see F6.

**Findings**

- **F1.** BLOCKING, design. D5 and the Constraints root cause. A hub still on a pre-change build keeps swapping the farm through its own start script. `startFarmOverSSH` rewrites `start-<hub>` from the calling hub's own lym on every start, including the gate calls' background start while no farm is connected. A pre-change hub (such as OSL46 before its hand step) therefore re-installs the old `startScriptRun`. That script fetches and installs its own unsigned build whenever no server holds the lock: after a farm reboot, a kill, or a drain. It moves the release's `lymfarm` to `lymfarm.previous`. The farm then runs a pre-change server that knows no pin, Neve's listener swaps it back through the old frames, and the two builds alternate at every farm restart. The record's premise that D5's script change closes the start-script path holds only once every paired hub runs the new build, and the record does not bound this. Evidence: `internal/gatecli/farmssh.go:312-316, 470-486`; `internal/gatecli/pair.go:735-745, 822-843`.
- **F2.** MEDIUM, design. D5's "runs the installed server, or the previous one". `lymfarm.previous` need not be a release. After the old-frames migration it is the pre-change build; after any start-script fetch it is whatever was installed before. When the release's server fails its start probe, the script execs `previous`, so the farm runs a non-release server. That contradicts the Scope line "An end to every farm server swap … to a build that is no verified release". Evidence: `internal/gatecli/pair.go:756-760`.
- **F3.** MEDIUM, design. D4's rollback. `restorePrevious` puts `lymfarm.previous` back when a swapped start's probes fail. Right after the migration that is the pre-change `lymfarm`, which takes unsigned update frames from any caller and knows no pin or release. The record says only that the release is dropped and its build refused. It says nothing about the farm now running code that reopens the fault, or how a release later reaches it. Evidence: `internal/farmserve/serve.go:241-251`, `internal/farmserve/update.go:482-495`.
- **F4.** BLOCKING, design. D6's install condition against the plugin mirror's skip. D6 step 2 skips a plugin that is not installed, as `syncPlugins` does. On such a receiver the cache tree never matches the manifest's plugin hash, so "any of … plugin tree differs" holds at every offer. Every offer then reinstalls, restarts every long-lived `lym` and drains the listener, without end. The same holds when Claude Code rewrites the cache version directory itself (the deploy's own comment names build-on-first-run files in the cache). Evidence: `tools/deploy/main.go:292-297, 313-318`.
- **F5.** LOW, design. D6's install target "beside `selfexec.LymBinary`". A listener started from a dev `lym` resolves that path to `.dev-bin`. A dev binary holds no verified release, so the listener installs the release into `.dev-bin` and leaves the production install as it was. Evidence: `internal/selfexec/binary.go:48-68`, `internal/gatecli/pair.go:560-569`.
- **F6.** MEDIUM, design. D7's "the start that replaces a running listener once it records no active run". No such start exists. `startFarmListener` returns early for a live listener with the same address, token and forward, so after a deploy it replaces nothing. With a changed setting it blocks in `awaitListenerDrain` while runs are active, so a deploy could wait on gate runs. The record names this start as if it existed, without saying it is new or how it treats active runs. Evidence: `internal/gatecli/pair.go:543-558, 589-603`.

**Tool calls**

1. Grep for `restorePrevious`, `Swapped`, the background start callers, the setup script's install-dir lines and the deploy launchers: the manifest lacked the server's restart and rollback callers and the background start caller.
2. Read `internal/farmserve/serve.go:215-259`: the manifest lacked the swapped start's probe and rollback path.

I created no throwaway repository.
