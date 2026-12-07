```yaml
lens: existing-paths
outcome: reported
```

My lens was existing-paths: for each piece of state the record adds or changes, which code that already runs also reads or writes it.

**Findings**

- **MEDIUM — D6, D14: a second mechanism for setting a dependency kind's cache path.**
  - Evidence: every server dependency kind already has a `settings` method in `internal/farmserve/language.go`. `nugetLockDependencies.settings` in `internal/farmserve/dotnet.go` returns `NUGET_PACKAGES=` plus `d.cache(root)` from code, and `cachePath` and `cacheDirNames` already name each kind's directory. Only Python spells its path in YAML.
  - D6 adds a `{dependencies}` placeholder to the `run_settings` YAML (and to the known list at `langtable.go:789`), and D14 builds `npm_config_cache` on it. The cache directory would then reach a run through two routes: kind code (go-sum, nuget-lock) and YAML (uv-lock, npm-lock).
  - Fix: either route `UV_FIND_LINKS` and `npm_config_cache` through each kind's existing `settings` method and drop the placeholder, or state why the placeholder replaces `settings` for every kind.
- **MEDIUM — D14: the trim may remove tarballs while `npm ci` reads them.**
  - Evidence: `internal/farmserve/trim.go` spares only items marked `inUse`, which it computes from running binaries. The optional `usageMarker` seam exists so a dependency kind can mark its items in use.
  - D14's install step reads `_cacache` content for the whole of `npm ci`, but the record says nothing about usage marking or trim. A trim that runs during the install can delete content. pacote then falls back to a fetch, which fails offline, so the run fails at random.
  - Fix: name `usageMarker` (or an equivalent) for npm-lock's items while a run is installing.
- **MEDIUM — D14: shared-cache writes from concurrent runs are not addressed.**
  - Evidence: a farm run's commands share the server's user, and the server creates the cache with mode 0o755 in `internal/farmserve/dependencies.go`. So every run's `npm ci` can write under `{dependencies}/_cacache`, for example index entries or a `tmp` directory.
  - The record claims a by-digest read alone and pins nothing about writes, while concurrent runs and the server's own install, which writes through `os.OpenRoot(cache)`, touch the same directory.
  - Fix: say whether runs may write the shared cache. Otherwise give each run an `npm_config_cache` in `{temp}` that points at the shared content read-only, or state that cacache's atomic writes make sharing safe, and pin that in D14's real-npm test.
- **LOW — D2, D8: the row's `tool_paths` field has no reader today.**
  - Evidence: the only use of `ToolPaths` is its declaration at `internal/langtable/langtable.go:310`. `pythonimpact` hard-codes `.venv`, `__pycache__` and `.pytest_cache`, and so does `redfirstpython.go` through `pythonimpact.VenvDirName`.
  - D8 makes the shared core read `tool_paths`. That holds for Python only if the core keeps the Python-only `.pyc` and `pyvenv.cfg` drops in Python's reader. The record says "derivations are unchanged" without naming those drops.
  - D2's `[node_modules, coverage, .vitest]` takes effect only through D8.
  - Fix: say that the `.pyc` file drop and the `pyvenv.cfg` directory drop stay in Python's reader.
- **LOW — D14: the farm tree may or may not include `node_modules`; unverified.**
  - Evidence: the farm attempt sends the tree through `sendTree` in `internal/gatecli/farmattempt.go` (line 592) and reads the worktree's `info/exclude` and `core.excludesFile` (line 55). Whether a gitignored `node_modules` stays out I could not confirm within my call budget.
  - If an ignored `node_modules` were sent, `npm ci` would delete it and reinstall. That works, but it costs a large send on every call.
  - Fix: state that the tree sent leaves out gitignored paths, as it does for `.venv`, or name `node_modules` in the excludes.

**Paths traced, by decision**

- **D3 (counter readers)** — survives once routed through the registry, as D3 lists:
  - `gatecli/tierrun.go:219` `newCounter`
  - `tierrun.go:291` test-cache reuse (`Counter` equality, which is name-neutral)
  - `tierrun.go:841` the `counterVSTest` discovery check
  - `green.go:149` copies `Counter` (neutral)
  - `farmroute.go:161` VSTest
  - `farmattempt.go:557` `newCounter`
- **D6 (wheel directories)** — survives the rename. The placeholder runs into `settings`, which breaks the consistency (finding 1).
  - `farmserve/python.go:53,58` (`cacheDirNames`, `cache`)
  - `gatecli/farm.go:380` (the hub fetch directory)
  - `langtable.go:296,789` (placeholder fill and known list)
- **D14** — trim and concurrency break (findings 2 and 3).
  - `farmserve/dependencies.go` install into the cache through `cachePath` and the held check at `language.go:232`: survives, provided the `_cacache` layout is expressed through `cachePath` and the layout's dependency-file and held-marker checks.
  - Trim (`trim.go` `inUse`): breaks, finding 2.
  - Shared writes by runs: unaddressed, finding 3.
- **D2, D8 (`tool_paths`)** — no reader today, so the new readers start fresh (finding 4).
- **D14 (tree send)** — `farmattempt.go` `sendTree` and excludes: unverified (finding 5).

**Tool calls**

1. Grepped the readers of `ToolPaths`, `Counter`, the wheel directory constants and the placeholders: my context lacked the reader sites outside the files the writer had read.
2. Grepped the tree-send and read-only mount paths in `farmroute` and `farmserve`: needed to know whether the cache and tree reach runs, and how.
3. Read `farmserve/dependencies.go` lines 40 to 80 and the `settings` sites in `golang.go` and `dotnet.go`: needed the existing server install path and the per-kind settings seam.
4. Grepped `trim.go` for `inUse` and `usageMarker`: needed the trim's guard on items in use.
5. Grepped `gatecli`, `farmlisten` and `farmwire` for the tree archive: looked for how the tree is built.
6. Grepped `farmattempt.go` for `sendTree` and excludes: located the tree send; the exclude semantics stayed unconfirmed.
