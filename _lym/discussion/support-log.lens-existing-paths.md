```yaml
lens: existing-paths
outcome: reported
```

Task: existing-paths lens review of the python-support decision record and support log.

**Findings**

1. **BLOCKING: D4 with D5. Red-first's base checkout is shadowed by the worktree's editable install, or has no `.venv` at all.**
   - Evidence: `redfirstdotnet.go` exports the base to `<dir>/base` and runs the tier with `checkoutRoot` set to that checkout (lines 95–123). For dotnet, `dotnet test <project>` builds the checkout itself.
   - Under D5 the tier command is `.venv/bin/python -m pytest`. Run in the checkout, that command finds no `.venv`, because the export holds only tracked files. Every named test then errors, and under D4 "a collection or import error counts as red". So red-first passes vacuously.
   - If the command reaches the worktree's `.venv` instead, its editable install resolves `import pkg` to the worktree, which holds the head's code. The "base" run then tests the fixed code, and red-first fails a real red test.
   - The record does not say how the checkout gets an interpreter, or how imports reach the base's code. Options are running `gate.build` in the checkout or putting the checkout first on `PYTHONPATH`.
   - It should also separate a missing interpreter or venv (exit 127, or pytest exit 4) from a test's import error, so a broken environment never counts as red.

2. **BLOCKING: D5 and D7 on the farm. A kept build copies `.venv` into a later run at a different path.**
   - Evidence: `farmserve/buildstore.go` keeps a passing build's tree and copies it out for later runs. `docs/dotnet-hub.md` says "output that records the tree's absolute path names that run's path".
   - A venv records absolute paths: script shebangs, and the editable install's `.pth` or finder pointing at the building run's tree.
   - A later run that starts from the kept build therefore imports the project from the first run's directory. That directory is gone, which gives an ImportError, or it holds other code.
   - The record is silent. It needs one of these: a non-editable install of the project, a relocatable venv (`UV_VENV_RELOCATABLE` / `--relocatable`) plus no editable project install, or a python row that never keeps builds.

3. **MEDIUM: D3. Exit code 5 counting as a pass meets every path that reads the raw tier exit code.**
   - Evidence: `gatecli/run.go:794` fails on `record.ExitCode != 0`, and the same code feeds `haltExitCode`, the green record and the call's exit. `farmRerunCause` reruns a failed farm result on this machine.
   - Dotnet avoided this with `--ignore-exit-code 8` in the command. pytest has no such flag, so the mapping must happen where the tier's result is judged, before any of these readers see it.
   - The record states the behaviour but not that the counter's verdict replaces the exit code for every reader. Without that, a narrowed run that collects nothing fails the gate, and on the farm it triggers a local rerun.

4. **MEDIUM: D2. Untracked Python artefacts send every diff to Whole.**
   - Evidence: `DeriveDiff` and impactset diff "untracked files included". D2 runs Whole for "a changed path neither inert nor `.py`".
   - pytest and the interpreter write `.pytest_cache/`, `__pycache__/*.pyc` and `.venv/` into the worktree. Any of them that is not gitignored becomes a non-`.py` changed path on every run.
   - D2's directory skip list covers the scan, not the diff's changed paths. D8 should require these paths in `.gitignore`, or D2 should drop them from the changed paths as inert by rule.

5. **LOW: D7 against the farm's existing dependency path.**
   - Evidence: the farm today sends a language's dependencies all-or-nothing. Tests that need missing ones skip, and `failOnCarriedToolSkips` / `toolSkipsStand` judge those skips.
   - D7's "keeps its Python tier runs on this machine" is a new pre-placement bar in `farmroute.go`, beside "the call's host is local". The record should say it bars placement, rather than relying on the existing send-none path. That path would run the build without wheels, fail it, and trigger a farm rerun.

6. **LOW: D6. Programs a farm run carries.**
   - `farmPrograms(e.cfg)` lists each language's `Program()`, so it would list only `python3`, while D6 also carries `uv`.
   - A hub test that skips for `uv` missing on the farm would not be failed as a carried-program skip.
   - Either name `uv` as a carried program of the python row or accept the bound.

**Paths traced**
- **D1:** `scope.go` dispatch, `scoperRedFirstMode`, `scoperSources`, buildcache `trims` and `farmroute.go` `scoperLanguages`. All survive as rows. The farm's hub-language rule ("dotnet means .NET, otherwise Go") must also read the row; D1's farm-language column covers it.
- **D2:** diff with untracked files breaks (finding 4). Inert paths and the green fingerprint survive.
- **D3:** `run.go` exit judging, green record and farm rerun break (finding 3). The results-file pattern survives, as for `trx`.
- **D4:** checkout export and head-file keeping survive. Running the tier in the checkout breaks (finding 1).
- **D5:** local `shared_build` survives. The farm kept-build copy breaks (finding 2).
- **D6:** toolchain provisioning per version and `toolchainDir` survive. The carried-programs list is partial (finding 6).
- **D7:** cache trim via `cacheItems` survives if the wheel directory is a row. The dependency fallback differs (finding 5).
- **D8, D9:** docs only, or a separate task; nothing running is touched.

**Tool calls**
- Grepped `redfirstdotnet.go` for build and checkout handling, `run.go` for exit-code judging, and `farmroute.go` for the local fallback. My context held only the subagent's summary of these, not how the checkout run and exit judging work.
- Grepped `redfirstdotnet.go` for shared build or checkout build, and `farmserve` for kept-build handling. I needed to confirm that kept builds are copied to a later run's directory.
