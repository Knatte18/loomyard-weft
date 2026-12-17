```yaml
lens: code-affected-set
outcome: reported
```

Task: find what the diff's changes force outside its own lines (lens `code-affected-set`).

## The set, per change

1. **Switch type and values** (`Config.Tenting`, `tentingNow`, `SetTenting`, `ConfigValue`)
   - Covered: `machinecli/setup.go`, `shuttlecli/tentingset.go`, `hubgeom/tentingset.go`, `hubview/actions.go`, all shuttleengine tests, and `sandboxhub` `confinesMost` (only boolean `true` confines most, so unchanged).
   - Covered: the `viewcli` header test decodes only `true` and `false`, so it stays valid.
2. **New state `TentingShim`**, read by everything that compares with `TentingOn`
   - Covered: bar, hub view, `viewcli`, broker start and relaunch refusal, sandbox judge, `lym claude`, login renewal, policy watch, budget alerts, restart watch and orch watcher.
   - Not covered: code lym runs (F1), the dobby's upkeep of creel's daemon (F2).
3. **Shim on PATH, with `LYM_WORKTREE`, `LYM_CODE_STORE` and `LYM_GIT_SHIM_DIR`, outside a tent**
   - Covered: `gitexec.RealGit` skips shims, `InCodeStore` and `tentOwnPair` also need `Inside()`, the Claude env file keys on the variable, and hub view actions scrub the variables.
   - Not covered: gate tiers, gate builds and drift steps (F1).
4. **`ShimLine` and `Unwrap`**
   - Covered: the one production caller, `reviveLine`, and `TestUnwrap`.
5. **`tenterRequiredError`, and required mode at shim**
   - Code and tests are covered.
   - Not covered: the comments that state required mode's scope (F5).
6. **`checkHostGit` message**
   - Covered: no test or doc still holds the old text "no session starts inside".
7. **Bar and hub view third button**
   - Covered: `reedengine` doc and tests, `docs/hub-view.md`.
   - Not covered: `docs/overview.md`, `docs/design/gui/spec.md` (F4).
8. **Machine setup counts shim**
   - Covered: the `HubNeeds` comment.
   - Not covered: `docs/overview.md`, `machinesetup/doc.go`, `items.go` (F4, F5).
9. **Rule documents**
   - Covered: one bullet each in two pattern files.
   - Not covered: F3.
10. **Stencils, declared PATTERN changes, commit trailers**
    - No stencil describes the switch or the shim, no PATTERN change is declared, and the range has no trailer.

## Findings

**F1. BLOCKING, design. `internal/shuttleengine/tenter.go:148` (`codeRunConfinement`)**
- **Summary:** At `shim`, code lym runs from a shim session keeps the git shim on its PATH, with the three shim variables set.
- **Cause:** The function returns the zero `Confinement` for any state but on. The shim directory is stripped only through `codeRunPath`, which that return skips. With a zero `Confinement`, `LineWithEnv` returns the line unchanged, and the child inherits the caller's environment.
- **Effect:** A shim agent's `lym gate test`, a card's Verify line and drift steps all run the worktree's tests with `git` resolving to the shim. Tests and build scripts that run `git` by name go through it, and one that writes the code store is refused or sent to the broker.
- **Rule broken:** `PATTERN-tent-git-writes`: "code lym runs gets a PATH without it", and gate tiers and verify lines "run with each shim directory taken off PATH". `shuttleengine/doc.go` says the same: "Code lym runs gets a PATH with every shim directory removed, and no such variable."
- **Evidence:**
  - `internal/shuttleengine/tenter.go:148`, `internal/shuttleengine/tentaccount.go:206-216`
  - `internal/tenting/paneline.go` (`LineWithEnv`, zero case), `internal/gaterun/child_unix.go:40`
  - `internal/driftengine/steprun.go` (`environ := slices.Concat(os.Environ(), …)`)
  - A search found no other production use of `StripGitShimDirs`, and no scrub of these variables in the gate or drift packages.

**F2. MEDIUM, design. `internal/beamcli/dobbyprime.go:115` (`ensureCreelWhileTenting`)**
- **Summary:** At `shim` the prime's dobby does not keep creel's daemon up, though a shim session's `add`, `commit` and `reset` need it.
- **Cause:** The function returns early for any state but on. The shim's client, `BrokerClient`, is built with no spawn, so it starts no daemon.
- **Effect:** When the daemon has exited, as after a binary replace, a forwarded write retries to its cap and fails. The error then says "the prime dobby starts creel's daemon on its next tick while tenting is on", which does not happen at `shim`. Another creel verb run in the session can start the daemon, since it is outside a tent, so the failure is not certain each time.
- **Also stale once fixed:** that message, the function's comment, `beamcli/doc.go:333` and `pattern/PATTERN-strand-broker.md:110`.
- **Evidence:** `internal/beamcli/dobbyprime.go:106-118`, `internal/creelcli/brokerdial.go` (`NewClient(geometry, creelengine.Claim{}, nil, …)`), `internal/creelengine/brokercall.go:46`.

**F3. MEDIUM, consistency. `pattern/PATTERN-gitrepo-client-boundary.md:3`**
- **Summary:** The rule documents still say the shim and its hooks exist only inside a tent.
- **Places:**
  - `pattern/PATTERN-gitrepo-client-boundary.md:3`: "runs the commit hooks inside the tent", which contradicts the bullet the diff edited in the same file.
  - `PATTERN.md:37`: "(tent shim: agent git, hooks in-tent)".
  - `pattern/PATTERN-tent-git-writes.md`, "Routing and the shim's table": the hooks run "inside the tent".
  - Same file, "The start check": only a *tented* launch or revival is said to be refused for a missing host git policy. A shim start now is too.

**F4. MEDIUM, consistency. `docs/overview.md:818`**
- **Summary:** The overview and the GUI spec still describe a two-value switch with three states, and a shim for tented sessions only.
- **Places:**
  - `docs/overview.md:818-824`: "Tenting has three states", and the bar shows "an `on` and an `off` button".
  - `docs/overview.md:416` and `:841-844`: the shim is what "a tented session" finds. The host git policy refusal just below is also described for tented sessions only.
  - `docs/overview.md:1233`: kernel items for "a hub with `shuttle.tenting` on", while `machinecli/setup.go:87` now counts `shim`.
  - `docs/design/gui/spec.md:85-88`: "three states", with `on` and `off` alone flipping the switch.

**F5. LOW, consistency. `internal/shuttleengine/doc.go:132`**
- **Summary:** Go comments still state the old set of states or the old scope.
- **Places:**
  - `internal/shuttleengine/doc.go:132`: "Tenting has three states … on, off and n/a", in a package doc the diff edits further down. Its required-tenter paragraph also covers only the switch on.
  - `internal/shuttleengine/tenter.go:292` and `:592`: `required` and `RequireTenter` are said to apply "only while tenting is on". `launchWithShim` and `reviveWithShim` now refuse on them too.
  - `internal/shuttleengine/tenterreach.go`, `checkHostGit`: "A session inside tenter commits only through git the host runs", though shim starts now call it.
  - `internal/tenting/gitshim.go:20` and `hostgit.go:29`: the variables are said to be carried by a tented session.
  - `internal/shuttleengine/claudeengine/command.go:350` and `claudeengine/doc.go:43`: the shim prepend is said to be for a tented session.
  - `internal/machinesetup/doc.go:17` and `items.go:230`: kernel items are for hubs that turn tenting on.

## Tool calls (4 of 6)

1. Searched for prose and assertions naming the switch, its buttons and the removed refusal text, and read `machinesetup/doc.go`. My context held only the hits of a narrower search.
2. Read `gatecli/tenting.go`, `gaterun.NewShellChild` and every use of the shim variables outside shuttleengine, tenting and the shim packages. The manifest had the call sites but not how an unconfined child gets its environment.
3. Searched the stencils, specs and package docs for tent wording. My earlier stencil search returned nothing, and the hub's stencils lie under `_bolt`.
4. Searched the gate and drift packages for environment scrubbing, and creelcli for which clients can start the daemon. F1 and F2 depended on both.

I created no throwaway repository.
