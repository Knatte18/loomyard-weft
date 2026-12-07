```yaml
lens: existing-paths
outcome: reported
```

Task: existing-paths lens over the round-2 discussion record, tracing where each decision meets code that already runs.

**Paths traced, per decision**
- D2 and D10, the local `node_modules`: `gatecli` builds locally only for a tier that runs on this machine. `farmroute.go:468` and `:612` call `runBuild` only on the local placement or the local rerun, and `farmBuild` (`:486`) sends the build to the farm instead. — **breaks**
- D14, the farm build and kept tree: `farmattempt.go:268-291` sends `gate.build` as the first command under `build.key`. `farmBuild` keys it by `e.callID`. `runsession.go` `run` skips `Commands[0]` on reuse, and `keepBuiltTree`/`copyTree` (`buildstore.go:91-140`) copy symlinks verbatim, so `node_modules/.bin` survives. — survives
- D14, the run-preparation seam: `language.runSettings` (`language.go:137-139`) passes `temp` to the toolchain's `settings` and only `root` to the dependency kind's. The record's reason for a new seam (dependency `settings` lacks temp) reads the code right. The run's `tmp` is per run, so a per-run `npm-cache` survives the kept-build reuse. — survives
- D13 and D14, the held files: `missingDependencies` (`language.go:213-238`) reads `layout.HeldFiles` and `cachePath`. `markHeldDependenciesUsed` (`:252-269`) calls `usageMarker.markUsed` with the same files. A single content path that is both file and marker fits both. — survives
- D3, the wire's results format: `runsession.go` `run` reads `request.JUnitResults` to send the results file. D3 replaces that field by a format name under a protocol bump, so this reader moves with it. — survives, provided the part edits `runsession.go` too, which the bump forces
- D6, the old directories: `farmWheelDir`, the server's RAM root and `linkSharedCaches` are already named in D6. — survives

**Finding**

- **BLOCKING, design.** Location: `_lym/discussion/decision-record.md:67-72` (D2) and `:218-220` (D10).
  - Summary: on a farm-enabled TypeScript hub, no path makes the worktree's `node_modules`, and D10's stated way forward cannot make it either.
  - Mechanism: a vitest tier placed on the farm runs `gate.build` only on the farm (`farmBuild`, `internal/gatecli/farmroute.go:486`). The local `runBuild` runs only on local placement or a local rerun (`farmroute.go:468`, `:612`). So a gate call whose vitest tiers go to the farm installs nothing locally. D2's "Locally it makes the worktree's `node_modules`, which the tiers and D10's red-first link read" is false for that hub. D10's red-first then fails with the missing-`node_modules` cause. Its way forward, "a gate call whose tier runs the shared build", is placed on the farm again and still makes none, so a fresh task worktree's red-first never runs.
  - Fix: D10 names a local call (the call's host set to local) as the way forward. Or red-first runs the row's install itself when `node_modules` is missing. Either way, D2's "Locally" sentence states the farm case.
  - Evidence: `internal/gatecli/farmroute.go:468-475`, `:484-490`, `:612-618`; `internal/gatecli/farmattempt.go:268-291`.

No throwaway repositories were created.

Tool calls:
1. Grepped `farmserve/python.go` settings, the server seam types and `farmattempt.go` build commands: the context lacked how farm run settings and build commands are assembled.
2. Read `farmserve/language.go:150-270` and grepped `settings`/`markUsed` callers: the context lacked the dependency seams and the usage-marking caller.
3. Read `language.go:115-140` and grepped the run temp dir and run user: the context lacked `runSettings` and which seam gets `temp`.
4. Grepped `buildsFirst`/`runBuild` callers and read `build.go:1-40`: the context lacked where the local shared build runs.
5. Read `farmroute.go:455-500` and `:600-625`: the context lacked how a farm-placed tier treats the local build.
6. Grepped `redfirstpython.go` for venv and host handling: it returned nothing, since the file name differs.
