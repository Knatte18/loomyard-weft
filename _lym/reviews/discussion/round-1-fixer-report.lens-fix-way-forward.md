```yaml
lens: fix-way-forward
outcome: reported
```

Lens: fix-way-forward. I checked whether each refusal, error, next step, row and test that the fix introduced can be reached and leads to progress.

Ways forward the fix introduced, and whether each holds:
- D10, missing `node_modules` leaves no JUnit file: a run fails, but nothing names the cause or how to recover. See finding 1.
- D10, unjudged message names the vitest root: holds. It points at the tier's `dir` or the vitest config, and both are things the hub can change.
- D11, `--passWithNoTests` on narrowed invocations: holds. A share that matches no file passes with zero tests.
- D13, 401 or 403 keeps the run local with a cause naming the entry and the registry host: holds.
- D14, run-preparation seam returns `npm_config_cache`: holds. The row's `run_settings` are farm-only: `internal/langtable/langtable.go:266` says "over every build and command of a farm run". So `npm_config_offline=true` never reaches the local `npm ci` in `gate.build`, and the local install still has network access.
- D14, a kept tree skips the build and installs nothing: holds.
- D3 criterion, a stand-in script copies a recording to the path its `--outputFile.junit=` word names: holds. On the farm the word is `junitXMLArg + "$LYM_JUNIT_FILE"` (`internal/gatecli/farmattempt.go:296`), which the shell expands before the script reads it. This assumes D3's vitest word takes the same shell-expanded `$LYM_JUNIT_FILE` form.
- D12, bound for a self-contained binary: the bound names no recovery. See finding 2.
- D2, `shared_build: true` on vitest tiers as what installs `node_modules` on the farm: a tier without it fails, and nothing names the cause. See finding 3.

Findings:

1. MEDIUM. D10: "a worktree that holds none leaves the run no JUnit file."
   Red-first on a worktree that has never run a gate call fails at step 1 with "judged none of its tests". Nothing names the missing `node_modules`, or a build-running gate call as the fix.
   Evidence: D10 step 1 reads "no readable JUnit file: the run judged none of its tests and fails". D10 runs no shared build in the checkout (`red_first_shared_build: false`), so red-first never makes `node_modules` itself.
   Proposed change: when the worktree lacks `node_modules`, red-first fails with a cause that names it and the `gate.build` call that makes it. Or D10 states that bound and D17's hub doc names the step.

2. LOW. D12's new bound: "a Homebrew-on-Linux keg or a source build ... fails on the farm instead of staying local."
   The bound says where the run fails but not how the hub gets past it. D14's script bound names `farm: false` or `gate.farm.toolchains` for the same kind of problem.
   Proposed change: add the same pointer to D12's bound, or point it at an official Node tarball.

3. LOW. D2: "on the farm it installs offline from the run's npm cache (D14), so the farm needs no install step of its own."
   With the install step gone, a farm vitest tier without `shared_build: true` runs with no `node_modules` and fails. No cause names the missing build. D2 requires the setting, but the farm path no longer guarantees the install.
   Evidence: `buildsFirst` reads only `run.tier.SharedBuild` (`internal/gatecli/build.go:120-121`).
   Proposed change: state this bound in D2 and in D17's hub doc, or make shared-tier validation for a `vitest` counter require `shared_build`.

I created no throwaway repositories.

Tool calls:
- `grep` of `run_settings` and `RunSettings` uses, and of `junitXMLArg` and `JUnitFileEnv` in `internal/gatecli/farmattempt.go` and `internal/farmwire`: my context did not show whether run settings apply locally, or how the farm passes the JUnit path.
- `grep` of `RunSettings` in `internal/langtable/langtable.go` and the files that read it: to confirm the row's run settings are farm-only.
