```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the state each decision touches through the code that already runs.

**Paths traced, per decision:**

- D1, `scoperLanguages` and `farmLanguage` (`internal/gatecli/farmroute.go:135-146`): survives. A row's farm language replaces the map, and `none` must keep Go.
- D1, `NarrowingTrusted` (`internal/gateslot/config.go:204-228`), read by `internal/loomcli/roundgate.go:45` and `internal/landingshed/finalize.go:1319`: survives. With no python source row a python hub is never trusted, so round and landing gates run whole. That is safe and matches D2's "landing gates run the whole suite".
- D1, `hubUpkeepCall` and `hubCacheTrim` (`internal/beamcli/dobbyprime.go:19-40`): survives. A python hub gets no upkeep call and no trim, the same as dotnet.
- D1, `farmPrograms` and `Program()` (`internal/gatecli/farmroute.go:443-455`, `internal/farmwire/dependency.go:29-40`): partial. D6 names two programs for the python language, but `Program()` returns one name per language. That name is used for PATH and for the tool-skip check. Covered by the D6 seam wording; I raise no finding.
- D3, the results file in `runCommandStep` (`internal/gatecli/tierrun.go:807-812`) and `farmBar` (`internal/gatecli/farmroute.go:180-181`): **breaks**. See F1.
- D3, exit-code readers: `gaterun.RunAttempt` (`internal/gaterun/attempt.go:140-167`) and about 40 `ExitCode` and `exit` sites across nine gatecli files. Survives only if D3's "judged as exit 0" is applied at one choke point before these readers. D3 lists its readers but not where the mapping sits. Not raised, since the rubric excludes call-site enumeration.
- D4×D5, the shared build inside red-first's checkout: `runTest` sets `request.root = request.checkoutRoot` (`internal/gatecli/run.go:129-130`), and `buildsFirst` / `runBuild` then run (`internal/gatecli/run.go:649-650`). **Breaks**. See F2.
- D4, red-first on the farm: `farmBar` keeps a call with `checkoutRoot` local (`internal/gatecli/farmroute.go:166-167`). Survives, so the linked `.venv` never reaches a farm.
- D4, the green record: `tierFingerprint(tier, cfg.Build, cfg.InertPaths)` (`internal/gatecli/green.go:333`). Survives.
- D2, `Inert` and `gate.inert_paths` (`internal/gateslot/config.go:67`, `:752`, `:804`): D2's "inert" is never tied to this existing reader. That is a consistency question for the holistic review, not an existing-path break.

**Findings**

F1 — BLOCKING, design. Location: `_lym/discussion/decision-record.md` D3 and D6/D7, the "farm route".
- **Problem:** D3 makes every pytest tier need `results: junit`. Today the gate writes its results file to a `lymtemp` directory on this machine, renders that path into the command (`internal/gatecli/tierrun.go:807-812`), and reads the file back locally.
- **Why farm runs fail:** `farmBar` keeps every tier that asks for a results file off the farm, "which the farm would keep" (`internal/gatecli/farmroute.go:180-181`). The record never says how a farm run's JUnit file gets back to the hub, or how the hub-local path is rendered for the farm. Either every pytest tier stays local and D6/D7's farm language is never used, or the farm writes to a path that doesn't exist there and the counter reads nothing.
- **Fix:** state how the farm route returns the JUnit file, and which path it renders, or state that pytest tiers stay local and drop the farm parts.

F2 — BLOCKING, design. Location: `_lym/discussion/decision-record.md` D4, the `.venv` link, together with D5's `gate.build`.
- **Problem:** red-first runs its tiers through `runTest` with `request.root = request.checkoutRoot` (`internal/gatecli/run.go:129-130`). For a tier with `shared_build`, `runTest` runs the hub's `gate.build` first (`internal/gatecli/run.go:649-650`, `internal/gatecli/build.go:38`). Nothing exempts a checkout call.
- **Effect:** D5's documented build makes `.venv` with uv. Inside the checkout, `.venv` is D4's link to the worktree's `.venv`, so the build recreates or reinstalls the worktree's own `.venv` through the link, or replaces the link. That can need the network. The support log rejects "running `gate.build` again inside red-first's checkout", but no decision stops the existing path from doing it.
- **Fix:** D4 states that red-first's tier runs skip the shared build, and how that is done.

Tool calls:
1. `tierrun.go:795-830`, roundgate and finalize `NarrowingTrusted` sites, `dobbyprime.go:15-40`: the results-dir path and the narrowing and dobby readers were not in context.
2. Results wording in `farmroute.go` and the list of exit-code reader files: needed to check whether the farm returns a results file and where the exit code is read.
3. Outlines of `gaterun/attempt.go` and `gatecli/build.go`: the farm attempt's exit handling and when the shared build runs.
4. `redfirstdotnet.go:40-60` and red-first's `runTiers` / `checkoutRoot` sites: to see which runner red-first calls in the checkout.
5. `buildsFirst` / `runBuild` callers and the head of `runTest`: to confirm a checkout call runs the shared build with no exemption.

I created no throwaway repositories.
