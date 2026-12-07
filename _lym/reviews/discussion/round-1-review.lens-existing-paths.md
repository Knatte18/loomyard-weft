```yaml
lens: existing-paths
outcome: reported
```

Task: existing-paths lens. I traced the existing code paths that write or read each state the record's decisions change.

**Paths traced, per decision**

- D3: the green record hashes the tier's `Counter` and `Results` (`internal/gatecli/green.go:150`). Survives, because the values keep their names.
- D3: `farmcore.RunBar` reads `VSTest`, `ResultsFile` and `JUnitResults` (`internal/farmcore/placement.go:115-119`), fed from `internal/gatecli/farmroute.go:161-163`. Survives: a vitest JUnit tier gets `JUnitResults` true and meets the invocations bar. The record misplaces the `VSTest` boolean (finding 6).
- D3: the farm server reads `request.JUnitResults` in `internal/farmserve/runner.go:165` and `internal/farmserve/runsession.go:144`. Survives if both read the results-format name D3 puts on the wire.
- D3: the `*pytestCounter` assertion gates the farm results file (`internal/gatecli/farmattempt.go:563`). Survives, because D3 routes it through the registry entry.
- D4: today `planKinds[PlanNone]` seeds both C# and Python on every hub (`internal/planparser/plankind.go:24`). Survives: under D4 a Go hub seeds nothing, and `go-packages` reads cards by package.
- D6: the RAM-root sweep removes every directory that is not shared (`internal/farmserve/ramroot.go:88-103`). Survives: the old `pythonwheels` directory goes once it leaves `cacheDirNames`.
- D6: `linkSharedCaches` keeps each language's cache in a directory shared across servers (`internal/farmserve/ramroot.go:106-121`). Breaks partly (finding 5).
- D6: the hub's fetch directory `farmWheelDir` (`internal/gatecli/farm.go:379`). Breaks partly (finding 5).
- D10: the shared build in a red-first checkout run. Today `buildsFirst` reads only `tier.SharedBuild` (`internal/gatecli/build.go:121`), and no red-first path skips it. Breaks (finding 1).
- D10 and D2: a fresh worktree's `node_modules` meets the farm's shared build. Breaks (finding 2).
- D13 and D14: `HeldFiles(dep)` serves `markHeldDependenciesUsed` (`internal/farmserve/language.go:252-268`) and `lackingDependencies` (`internal/farmlisten/dependencies.go:550`). Breaks (finding 3).
- D14: a reused kept build skips the build and lays out the stored tree (`internal/farmserve/runsession.go:202-214`). Survives but grows the stored tree (finding 4).

**Findings**

1. **MEDIUM — design — D10 (`internal/gatecli/build.go:121`).**
   D10 says red-first "starts reading" `red_first_shared_build` and runs no shared build when the field is false. That silently changes the Python row.
   - Today a Python red-first run does run `gate.build` in the checkout. Every Python tier sets `shared_build: true` (`docs/python-hub.md:42,90`), `buildsFirst` reads only `tier.SharedBuild`, and `internal/gatecli/run.go:141` resolves the build's dir against the checkout.
   - So today `uv sync` runs in the checkout against the linked worktree `.venv`. Yet `docs/python-hub.md:111` claims red-first runs no build there.
   - D10 changes this observable Python behaviour, and the record does not say so. D8 claims Python's derivations are unchanged, and D10 says only that `python-checkout`'s node-id selection is unchanged.
   - Fix: D10 states today's Python red-first build behaviour with its evidence, and says that reading the field changes it for Python while .NET (true) keeps it.

2. **MEDIUM — design — D2, D14, D17 (`docs/python-hub.md:42`; `internal/gatecli/redfirstpython.go:204-234`).**
   Nothing decides how a worktree gets its `node_modules`.
   - Python's model makes `.venv` through `gate.build`. TypeScript's `gate.build` is `npx tsc --noEmit`, so a fresh lym worktree has no `node_modules`.
   - D10 links a `node_modules` that may not exist, and every local vitest tier fails.
   - The natural hub fix, `gate.build: npm ci && tsc`, runs on the farm as the run's first command after D14's install step. That `npm ci` runs without `--ignore-scripts` and breaks D14's bound that install scripts never run on the farm.
   - Fix: decide what makes a worktree's `node_modules` locally, and how D14's install step and a `gate.build` holding `npm ci` interact on the farm.

3. **MEDIUM — design — D13, D14 (`internal/farmwire/dependency.go:32-42,57-65`; `internal/farmserve/language.go:252-268`).**
   The npm-lock layout cannot name its files from a `farmwire.Dependency`.
   - D14 lays each tarball at `_cacache/content-v2/sha512/<hex>`, so the path depends on the sha512 digest.
   - `farmwire.Dependency` carries only `Name`, `Version`, `MetadataOnly` and `Language`. Every existing reader computes files through `layout.HeldFiles(dep)`: the hub's `lackingDependencies`, the farm's `markHeldDependenciesUsed` (which D14's usage marking relies on), and the server's `receiveDependencies` placement.
   - The record is silent on how a dependency names its digest. A new wire field would change a message's shape, and only D3's parts are named for the protocol bump.
   - Fix: state how an npm-lock dependency carries its integrity on the wire, for example the hex digest folded into `Version` as `WheelVersion` folds the CPython tag, and whether that raises `farmwire.ProtocolVersion`.

4. **LOW — design — D14 (`internal/farmserve/runsession.go:107,202-214`).**
   - A build-keyed request reuses the kept build tree and skips the build. D14's install step runs before the build on every run, so the stored kept tree holds the installed `node_modules`.
   - Every reuse copies that tree into RAM, and `npm ci` then deletes and reinstalls it.
   - The record is silent on whether npm-lock trees keep builds, or keep them without `node_modules`.

5. **LOW — design — D6 (`internal/farmserve/ramroot.go:106-121`; `internal/gatecli/farm.go:379`).**
   D6 says the farm server removes the old `pythonwheels` directory as it starts, and a hub's old wheels are fetched again.
   - The RAM-root sweep already drops the RAM-root entry once it leaves `cacheDirNames`.
   - Servers that share caches hold the real directory under the shared directory `linkSharedCaches` links to, which no sweep reaches.
   - On the hub, nothing removes the old `<farm dir>/wheels` directory, so it stays orphaned for good.
   - Fix: D6 names both old locations as removed, or states that they are left behind.

6. **LOW — consistency — D3 (`internal/farmcore/placement.go:68-73`; `internal/farmwire/runmessages.go:128-130`).**
   - D3 says the farm wire's `VSTest` and `JUnitResults` booleans are replaced. Only `JUnitResults` is on the wire.
   - `VSTest`, `ResultsFile` and `JUnitResults` are placement facts in `farmcore.RunFacts`, which `RunBar` reads for counter-specific bars. D3 says nothing on whether those facts move to the counter declarations or stay.

**Tool calls**

1. grep of `internal/farmserve/treestore.go` and the wheel-directory users: to find the kept-tree handling and who reads the D6 directory names, which the manifest lacked.
2. grep of the farmserve kept-tree and RAM-root functions: to find the reuse path and the start-time sweep D6 relies on.
3. Read `internal/farmserve/ramroot.go:50-135` and `internal/farmserve/runsession.go:195-235`: the sweep, the shared-cache links and the kept-build layout, which were not in context.

No throwaway repositories were created.
