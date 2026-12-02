```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I ran each function and branch the diff changes with a concrete input and checked the result.

**Functions and branches, with the case I ran:**

- **`runRequest` building `baseEnv` (`internal/farmserve/runner.go:129-133`): correct.**
  Case: the caller's session holds `SHELL=/bin/bash` and `LANG=en_US.UTF-8`, and the gate sets neither.
  `farmEnv` (`internal/gatecli/farmattempt.go:243`) drops session entries that are unchanged, so `request.Env` carries neither variable.
  `replaceEnv(baseEnv, request.Env)` keeps `SHELL=/bin/sh` and `LANG=C.UTF-8`.
  `Final.Apply` (`internal/gaterun/finalenv.go:26-51`) drops only names in `Set`, `Unset` and `GOFLAGS`, and neither name is among them.
  The command gets both values.
- **`replaceEnv` when a sent entry is `SHELL=/bin/bash` (`runner.go:227-238`): correct.**
  The sent name is marked replaced, the base entry is deleted and the sent value is appended, so the sent entry wins as the decision record's Goal asks.
- **`replaceEnv` when `request.Env` is empty or nil: correct.**
  `replaced` is empty, `kept` is a clone of the three base entries, and appending nil leaves them unchanged.
- **Prebuild branch, `attempt.BuildEnv = baseEnv` (`runner.go:172`): correct.**
  Case: `request.Prebuild` is true.
  `BuildEnv` is non-nil, so `RunAttempt` applies `Final` to it (`internal/gaterun/attempt.go:93-96`).
  The build gets `PATH`, `SHELL` and `LANG` plus the run settings, without the sent entries, which matches the earlier behaviour.
  `baseEnv` is shared, but `replaceEnv` clones it (`slices.Clone`) and `Final.Apply` builds a new slice, so neither mutates it.
- **Host environment leaking in: correct.**
  Every command's `Env` is non-nil after `replaceEnv`, so `child.go:60-62` never falls back to `os.Environ()`.
  A `SHELL` or `LANG` on the runner host cannot mask or replace the defaults.
- **Error paths:** the diff adds no failing call or error path, so I ran none.

**Findings:** none.

**Tool calls:**
1. `grep` of `FinalEnv.Apply` (`internal/gaterun/finalenv.go`) and `farmEnv` (`internal/gatecli/farmattempt.go`). My context had `farmRunRequest`'s call site but neither body, so it could not show whether `Final.Apply` drops `SHELL` or `LANG`, or whether the session's unchanged entries are sent.

I created no throwaway repositories.
