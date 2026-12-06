```yaml
lens: code-affected-set
outcome: reported
```

Task: review the code-affected-set lens. For each change in the diff, find what it forces elsewhere and whether the diff covers it.

**Per change: the affected set I found, and whether it is covered**

- **`WorktreeDependencies` gains a `ToolchainReader` argument; new `LocalCause`.** Callers in gatecli `farmDependencies` (hub language and extras) are updated. `TestWorktreeDependencies` is updated. The doc lines in `farmlisten/doc.go` and `farmroute.go` are updated. Covered.
  - `docs/gate-farm.md:214` still says an extra language sends "the dependencies of that language which the worktree's lock files name". That is not true for python as an extra (see A4).
- **`hubToolchain` interface: `callerToolchain(programs)`, `carriedFiles`, `anchorWayForward`.** Every entry in `hubToolchains` implements them. `writeToolchainRoot` and its doc are updated, and so is the `docs/languages.md` kinds table. Covered.
- **`hold(farm, toolchains, conn)` and `State.Held`/`Provisioned`.**
  - `accept.go` updates its caller.
  - `drop` resets `Held`.
  - `run.go` seeds `Provisioned`.
  - The socket admit check reads `Held`.
  - The state doc in `farmlisten/doc.go` is updated.
  - The `socket.go:228` refusal text names only the provisioned version. That still reads right, since the check now also admits held versions. Covered.
- **`listenerDrainCause` signature and the new drain cause.** `TestListenerDrainCause` is updated, as is the `farm.go:67` cobra help. `docs/gate-farm.md:190` and `python-hub.md` describe the drain. Covered.
  - The `draining` poll now starts toolchain programs once a minute, and they log at Info. This breaks `PATTERN-child-processes` (see A1).
- **New kinds `uv-python` and `uv-lock`.**
  - Both are in the langtable name lists and in every registry: `dependencyLayouts`, `hubDependencyKinds`, `serverDependencyKinds`, `hubToolchains`, `serverToolchains`.
  - The `docs/languages.md` table has both.
  - `PATTERN-language-table` lists registries generically, so it needs no edit. Covered.
- **The python row becomes a farm language.**
  - The farmserve tests that used "python" as the unknown language are moved to "cobol".
  - `langtable_test` farm facts and gate facts are updated.
  - Not covered: `internal/gateslot/template.yaml:87` (A2) and `docs/overview.md:1157` (A3) still say the farm languages are Go and .NET only.
  - `farmlisten/dependencies.go:342` says the `Program` field is "go or dotnet" (A5).
  - The `gateslot/config.go:492` validation does not name languages, so it is fine.
- **New on-disk wheel-root marker** (`held/<name>/<version>`, which lists the version's wheels).
  - `farmlisten.holdWheels` writes it.
  - `farmserve.heldWheelsItem` parses it and `farmwire.isWheelHeldMarker` classifies it.
  - The farmserve doc's trim and missing-dependency lines are updated.
  - Not covered: the format list in `PATTERN-sole-parsers` (A6).
- **New `lymdirs` constants** `FarmPythonWheelsDirName` and `FarmFetchedWheelsDirName`. They are used through `lymdirs` and the `FarmDirName` doc is updated. Covered.
- **New `execution` fields and `worktreeTree` fields.** Only the gatecli call sites set or read them. Covered.
- **Declared PATTERN changes:** the directive declares none, so there is nothing to check.
- **Commit messages and departures:** no commit in the range has a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed.
- **Stencil wording:** the diff changes no stencil.

**Findings**

- **A1. BLOCKING, design.** Location: `internal/gatecli/farm.go` (the `draining` closure's anchor recheck), with the log site at `internal/farmlisten/provision.go:97`.
  - Summary: the listener's drain poll now runs `CallerToolchain` once a minute. That spawns the toolchain programs (four for uv-python, one for go), and `runToolchain` logs each spawn and end at Info. `PATTERN-child-processes` requires Debug for a spawn inside a polling probe.
  - Evidence: `provision.go:97` and `:101` call `logger.Info`. `farm.go` shows `time.Since(anchorRead) >= anchorToolchainRecheck` inside `draining`. `pattern/PATTERN-child-processes.md` "Spawn observability" says "`Info` for a lifecycle spawn and `Debug` for a spawn inside a polling probe".
- **A2. LOW, consistency.** Location: `internal/gateslot/template.yaml:87`.
  - Summary: the comment on the `toolchains` key still says "the languages besides the hub's own, go or dotnet". python can now be named.
  - Evidence: `template.yaml:87`; the diff's `languages.yaml` farm block for python; `TestShipped_FarmBlocksOfEachFarmLanguage` now expects go, dotnet and python.
- **A3. LOW, consistency.** Location: `docs/overview.md:1157`.
  - Summary: the listener paragraph still says the farm is provisioned for "Go or .NET as `gate.scoper` names it". The diff adds Python lines a few lines below and leaves this line wrong.
  - Evidence: `docs/overview.md:1157`; the `001-docs.diff` hunk at `overview.md:1162`.
- **A4. LOW, consistency.** Location: `docs/gate-farm.md:214`.
  - Summary: it says a language named in `gate.farm.toolchains` sends "the dependencies of that language which the worktree's lock files name". python as an extra language sends no wheels. It reads its lock with an unversioned toolchain, and `readLockedPackages` returns nil for that.
  - Evidence: `docs/gate-farm.md:214`; the `uvlock.go` `readLockedPackages` check `own.Version == ""` returns nil; `farmchoice.go` passes `unversionedToolchain(extra)`; the `python-hub.md` farm section says "the CPython alone, with no wheels".
- **A5. NIT, consistency.** Location: `internal/farmlisten/dependencies.go:342`.
  - Summary: the comment on the `DependencySource.Program` field still says "go or dotnet". `uv-python`'s `dependencyProgram` returns "".
  - Evidence: `dependencies.go:342`; the diff's `language.go` `uvPythonToolchain.dependencyProgram`.
- **A6. LOW, consistency.** Location: `pattern/PATTERN-sole-parsers.md`, "Formats and their sole parsers".
  - Summary: the wheel-root marker is a new lym on-disk format (`held/<name>/<version>`, one wheel file name per line). Its writer is `farmlisten.holdWheels`, and `farmserve.heldWheelsItem` parses it. It is not added to the list, though the background says "A format another task adds joins this list with its sole parser".
  - Evidence: `farmserve/python.go` `heldWheelsItem`; `uvlock.go` `holdWheels`; the background file line "A format another task adds joins this list with its sole parser."

I created no throwaway repositories.

Tool calls:
1. Searched docs and code for stale farm-language, drain and provisioned-version text. My context did not hold doc text outside the diff.
2. Searched for the `farm.toolchains` key's definition and doc sites, and the gatecli doc's drain and fallback lines. The manifest did not cover them.
3. Read the gatecli farm/pytest doc span and the `docs/gate-farm.md` toolchains paragraph, to judge whether the existing farm docs still hold.
4. Searched docs and patterns for text naming only Go and .NET as farm languages, to find stale members of the affected set.
5. Read the `gateslot` `farm.toolchains` validation and the `docs/overview.md` listener paragraph, to check whether either names the farm languages.
