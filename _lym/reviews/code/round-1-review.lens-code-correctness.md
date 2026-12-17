```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff that adds the `shim` value of `shuttle.tenting`.

**List: branch, case run, verdict**

`tentingstate.go`, `config.go`
- `UnmarshalYAML`, `true` / `false` / `shim`: correct.
- `UnmarshalYAML`, null: yaml.v3 never calls the unmarshaler for a null node, so the field stays `""`, which reads as off. Correct.
- `UnmarshalYAML`, `on` / `yes` / `off` / `no`: **not correct**, F3.
- `UnmarshalYAML`, sequence or mapping: refused with an empty `got ""`. Acceptable.
- `ConfigValue`, zero value: returns `false`. Correct.
- `state()`, each value with the kernel enforcing and not: correct.
- `tentingNow`, load failure: returns the error, and callers fall back to the loaded value. Correct.

`gitshimstart.go`
- `launchWithShim`:
  - No lym binary, required and not required: correct.
  - Missing host git policy: returns an error and starts no session. Correct for a fresh launch. **Not correct** for a restart from on, F1.
- `reviveWithShim`:
  - No binary, required and not required, and the error paths: correct. They start nothing and record nothing.
  - Success: marks the run untented. Correct.
- `shimWrapper`:
  - Prime checkout: returns the line unchanged. Correct.
  - No git data: sets no `LYM_CODE_STORE`, so the shim passes every call. Correct.
  - Shim script write failure: returns an error. Correct.
- `tenterSeams.shimDir`, nil and set seam: correct.

`tenter.go`
- `launchWithTenter`:
  - Shim, with `outside` true and false: correct.
  - Switch changes from on to shim after `confined` was decided: still wraps in tenter, consistent with the prepared launch. Correct.
- `wrapPaneLine`, empty line, exit-only line, line with an exit tail: correct.
- `reviveLine`, shim / on / off / n/a: correct.
- `strandKeptOutsideTenter` at shim: maps to off. Correct.
- `codeRunConfinement` at shim: **not correct**, F2.
- `tenterRequiredError`, both values: correct.
- `Open` with `outside=false`, in the prime and in a pair: correct.

`paneline.go`
- `ShimLine`, value with a quote: correct.
- `Unwrap`:
  - Shim line with an exit tail, and with an opened session's end steps: correct.
  - `'env' ` followed by nothing, and an env line with no inner shell: returned unchanged. Correct.
  - Tenter line: correct, because its first word is the binary's path and never `'env'`.

Forwarded call from a shim session
- Daemon answering: placement and `gitCallerScope` need neither tenting on nor `Inside()`. Correct.
- No daemon answering: **not correct**, F4.

Bar, hub view, setup
- `tentingStateWords`, `tentingButtonValues`, `setTentingFromClick` (same value, n/a, unknown button), `SetTenting` (failed child), `tentingArgs` (empty value), the header flags, `hubSetupNeeds`, and the tmux conditions: correct.

**Findings**

**F1. MEDIUM, design. `internal/shuttleengine/tentingrestart.go`, `restartOnTentingChange`**
- Summary: a switch from on to shim stops the running session before the host git check, so a refused or timed-out check ends the run.
- `tentingTenter` answers `""` at shim, so `want` is false. The pre-check `tenterAcceptsRestart` runs only when `want` is true.
- `relaunchUnderAccount` then calls `stopForRelaunch` first and `prepareLaunch` second (`accountrelaunch.go:291-313`).
- `prepareLaunch` reaches `launchWithShim`, then `checkHostGit`. Its error goes to `endFailedRelaunch`, after the old session is gone.
- Before this diff, leaving tenter made no check that could refuse. The way into tenter is checked "before anything is stopped".
- Fix: at shim, run the same host git check before the stop, and on a refusal leave the session running with a notice.

**F2. MEDIUM, design. `internal/shuttleengine/tenter.go:148` (`codeRunConfinement`)**
- Summary: code that lym runs from a shim session keeps the git shim on PATH and the `LYM_*` variables, although the docs and the change description say it gets none.
- At shim the function returns the zero `Confinement`, so `codeRunPath`, which strips the shim directories, is never used.
- The child then takes the caller's environment:
  - `gatecli/run.go:255` and `:980-987`: `gateEnv(os.Environ())` drops only the strand name, the trace id and the prebuilt entries.
  - `driftengine/steprun.go:137`: passes `os.Environ()`.
  - `gaterun/child_unix.go:40`: runs the line as it is.
- A tier command, build step or verify line started by a shim session therefore runs its `git` through the shim. In the session's worktree, its `add` and `commit` go to the broker, and `stash`, `fetch` and the like are refused.
- This contradicts three texts:
  - `shuttleengine/doc.go`: "Code lym runs gets a PATH with every shim directory removed, and no such variable."
  - `PATTERN-tent-git-writes`: "code lym runs gets a PATH without it."
  - The change description: "None of them gets a shim or a tent at `shim`."
- Fix: strip the shim directories and the three variables from code runs at shim.

**F3. MEDIUM, design. `internal/shuttleengine/tentingstate.go:30` (`UnmarshalYAML`)**
- Summary: a hub file holding `tenting: on`, `yes`, `off` or `no` loaded before this change and now fails the whole shuttle config load.
- The field was a typed `bool`. yaml.v3 decodes the strings `y`, `yes`, `on`, `n`, `no` and `off` into a typed bool (`decode.go:678-693`).
- The new code accepts only the `!!bool` tag or the word `shim`. `TestLoadConfig_TentingOnlyFromTheHubDefault` pins the refusal of `on`.
- The failure is loud, with a way forward, but such a hub starts no session until its file is edited. No reinterpretation ships, and the change description does not mention the case.
- Fix: accept the forms the bool field accepted.

**F4. MEDIUM, design. `internal/beamcli/dobbyprime.go:115` (`ensureCreelWhileTenting`)**
- Summary: at shim the dobby never starts creel's daemon, so a shim session's `git add` or `commit` fails when no daemon answers.
- The function returns nil for every state but `TentingOn`.
- The shim's client gets a nil spawn (`creelcli/brokerdial.go`, `BrokerClient`), so it starts no daemon, retries up to its cap and fails.
- Its error then says "the prime dobby starts creel's daemon on its next tick while tenting is on" (`creelengine/brokercall.go`), which never happens at shim.
- Another creel verb run outside a tent can start the daemon, so the failure is not certain.
- Fix: keep the daemon up at `TentingShim` too, and correct that text.

**Tool calls** (5 of 6; no throwaway repository created)
1. `accountrelaunch.go` and `relaunch.go`: the order of stop and launch check, which context lacked.
2. yaml.v3 `decode.go`, plus a grep of the config packages: how a typed bool and a null decode.
3. `gaterun`, `gatecli`, `driftengine` greps: the environment of an unconfined code run.
4. `gateEnv`, plus the list of config validators: whether the gate filters the shim variables.
5. `LoadConfig`, plus a configengine grep: whether another step normalises or checks the value.
