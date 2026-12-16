```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced what each change in the diff forces outside its own lines and checked whether the diff covers it.

**Per change, the set found**

1. **`forAgent` now builds `Confinement.Env` from `innerShellEnv()`, so it is never nil and holds `SHLVL=1`** (`internal/tenting/tenting.go:473`). Readers:
   - `Argv` (tenting.go:742) and `LineWithEnv` (paneline.go:41) both apply `c.Env`. Covered.
   - `AgentConfinement` → `tentConfinement` (sessions, revivals, code runs) and `operatorLaunchInTenter`. Both are rewritten in the diff. Covered.
   - `CodeRunConfinement` reaches the new value through `tentConfinement`. Its users (`hubgeom/coderun.go:20`, the webster geometry, `cardverify`, `driftengine`, `gatecli`, `hardencli` `deployDevBin`) only pass the confinement to `Argv`/`Line`, and none of them asserts the env. Covered.
   - `hostgit.go:95` and `dobbyprime.go:70` build their own `Confinement` literals and never go through `forAgent`. They are unaffected, and both are git or prime confinements, not agent shells.
   - `TestForAgent` (tenting_test.go:489) compares only Tenter, ConfigDir, Values, TempDir and GitCheck, so it is not broken. The new `Env` promise is held by `TestOperatorLaunchInTenter` and the new hub test. Covered.
   - The pane-line goldens in `tenting_test.go:150-297` and `creelcli/smoke_broker_test.go:394` use `Confinement` literals, not `ForAgent`, so they are unaffected.
   - The `ForAgent` doc (tenting.go:424) and the package doc (tenting.go:17) are updated. Covered.
2. **`tentConfinement` now merges into `confinement.Env` instead of replacing it** (`internal/shuttleengine/tentaccount.go:242`). Its readers, `checkTenterStart` and `codeRunConfinement`, return the result onward. Expectations in `tenter_test.go` are updated: `TestCodeRunConfinement` env map at :462, `tentVars` at :920 and `codeRunVars` at :930 are in sorted `env` word order, which matches `LineWithEnv`. The function doc is updated. `withoutAccountVariables` blanks only account names, so it cannot collide with `SHLVL`. Covered.
3. **`operatorLaunchInTenter` now copies `launch.TentEnv` into `confinement.Env` instead of aliasing it** (`internal/claudecli/machine.go:382`). The only producer is `claudeengine/accountregistry.go:367` (`c.TentEnv()`), which is only read. `OperatorLaunch.TentEnv`'s doc (`accountkeeper.go:226`) is still accurate. The function's own doc (machine.go:322-338) lists the variables it sets without claiming the list is complete, so it is not made wrong. `TestOperatorLaunchInTenter` is updated. Covered.
4. **The new `SHLVL` name** (`internal/tenting/shelllevel.go`): it is one named constant, as `PATTERN-code-conventions` asks. Test literals `"SHLVL"` sit only in `_test.go` files. The shipped policy's `env.keep` (`agentpolicy/grants.yaml:425`) does not list `SHLVL`, which matches the diff's premise. The policy is unchanged, so no approval fixture is affected. Covered.
5. **Docs:**
   - `docs/overview.md:840` and the `internal/shuttleengine/doc.go:199` paragraph on variables inside tenter both now name the shell level.
   - `docs/research/area-trial-lyt-steps-4-7.md` preamble outcome and its `README.md` index entry got identical lines, and status stays `open`, as `PATTERN-research-preamble` requires (same-change update; outcome opens with the status).
   - `docs/research/area-outside-needs-survey.md:183,349` concern the removed closed area's interactive pane shell, a declined study, which this change does not act on.

   Covered.
6. **Repository rules, commit messages and departures:**
   - The constraints section declares no PATTERN changes.
   - No `Pattern-Departure:` trailer is needed: the change bypasses the rc read instead of granting it, which matches the goal's second idea and conflicts with no entry.
   - The `Root-Cause:` trailer on fe29896b names the dropped `SHLVL` that the diff restores.
   - No stencil is touched.

   Covered.

**Findings**

None. Every member of each change's affected set is either updated by the diff or unaffected by it.

**Tool calls**

1. grep for tests and docs asserting the tented env or `tentVars`/`codeRunVars`. Context lacked the test-side readers of `Confinement.Env`.
2. grep for pane-line goldens and other `SHLVL`/`bashrc` mentions across code and docs. Context lacked the repository-wide readers.
3. grep for goldens built on `ForAgent` and for the users of `AgentConfinement`/`CodeRunConfinement`. Context lacked the callers outside `shuttleengine`.
4. grep for `TentEnv` producers and operator launch paths. Context lacked who fills `launch.TentEnv`.
5. Read the doc of `operatorLaunchInTenter` (machine.go:320-339) and `shuttleengine/doc.go:190-225`. Context lacked the full prose both docs hold about the env.

I created no throwaway repositories.
