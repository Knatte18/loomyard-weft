```yaml
lens: code-correctness
outcome: reported
```

code-correctness lens: I ran each function and branch the diff adds or changes against concrete inputs, including the failure of each call it makes.

**Functions and branches, the case run, and the result**

- `tenting.forAgent` / `declaredAccountDir`:
  - placeholder declared with a nil resolver: refuses. Correct.
  - resolver returns `("", nil)`: refuses. Correct.
  - resolver returns an error: wrapped and refused. Correct.
  - placeholder not declared: the resolver is never called. Correct.
- `Confinement.LineWithEnv`:
  - `Env{"A":"", "B":"1"}` with `Session` and an env entry `B=x`: gives `'env' '-u' 'A' 'LYM_TENTED=1' 'B=1' B="$B"`. The caller's entry is last, so it wins, as `Argv` says it should. Correct.
  - Nil `Env`: the line is unchanged from before the diff. Correct.
- `Confinement.Argv`:
  - nil `Env` with `Session`: `maps.Clone(nil)` gives nil, which then becomes `{}`. Correct.
  - `Env` plus a caller env holding the same key: the caller's value overrides. The caller's map is not mutated. Correct.
- `Unwrap`: a stored line with `'-u' 'NAME'` and a value containing `'\''`. The loop skips every quoted word up to `'sh' -c`. Correct.
- `tentConfinement`:
  - nil resolver and nil reader: no `Env` is set. Correct.
  - Policy undeclared with a reader present: the engine's `TentEnv` alone is applied, so D3 holds without D2. Correct.
  - The resolver errors: the error propagates. Correct.
- `launchedTentAccount`: nil reader gives a nil resolver, which turns into the placeholder refusal; `found=false` gives the "names no account" refusal. Correct, but see finding 1 for an engine with no reader.
- `revivalTentAccount`:
  - GUID not found and no damaged directories: `NextTentAccount`. Correct.
  - GUID not found with one damaged directory: refuses. That matches D2's wording.
  - GUID found: uses the run directory's record. Correct.
- `codeRunTentAccount`:
  - empty strand name: `NextTentAccount`. Correct.
  - Name with one running record and one `done` record: the running one is picked. Correct.
  - Name whose matching record is stale: wrong account, see finding 2.
- `findRunningRunByStrandName`:
  - missing root: wraps `ErrNoRunRecord`. Correct.
  - Directory with no `run.json`: counted as "could not be read", see finding 3.
  - Tie on `CreatedAt`: `CreatedAt` is RFC 3339 UTC to the second (`run.go:781`), so string order is time order. Equal times keep the first directory in name order, which is deterministic. Correct.
- claudeengine `LaunchedTentAccount`:
  - `"2"` registered: correct. `"5"` unregistered: refuses naming `lym claude account register 5`. Correct.
  - `"default"`: the default account. Correct.
  - `""` or a name: `found=false`, which ends in the D2 refusal. Correct.
  - Inside an area: `accountLaunch` may write the onboarding mark on what is a read path. Benign, not a finding.
- claudeengine `NextTentAccount`:
  - Default directory: matches the default account. Correct.
  - Inside an area, numbered account: `registeredAccounts` uses the area-aware `accountConfigDir` (`accountregistry.go:172`), so the comparison matches. Correct.
  - Directory of no registered account: refuses naming the register verb. Correct.
- claudeengine `numberedTentAccount` / `defaultTentAccount`: a number on the default directory gives `CLAUDE_CONFIG_DIR` empty, which removes it; inside an area it is set; outside an area the default account removes it. Correct against D2.
- `OperatorLaunch` / `operatorLaunchInTenter`: `AccountDir` is `launched.ConfigDir`. `TentEnv` goes in as `confinement.Env`, and `launch.Env`'s `CLAUDE_CONFIG_DIR` overrides any same key. Correct.
- `Runner.launchWithTenter` / `checkSessionStart` / `checkTenterStart`:
  - Start: the run directory, with `account.json` written by `Prepare` before the check. Correct.
  - Open: the session directory. Correct.
  - Relaunch: `run.runDir`. Correct.
- `TentingChanged`:
  - Run of an unregistered engine with the switch turning on: it now fails at `engineFor` and returns the error bare. See finding 4.
  - `tenterAcceptsRestart`: `run.engine` and `run.runDir`. Correct.
- `hubgeom.TentAccounts`: no account keeper gives nil; a keeper that lacks the reader also gives nil. Correct.
- gatecli `codeRunConfinement`: outside a hub, accounts are nil and there is no Bolt directory, so no placeholders. Correct.
- reedengine `revivalCmd` / `SetRevival`: the GUID is passed through, and an error launches nothing. Correct.

**Findings**

1. **MEDIUM, design**, `internal/shuttleengine/tenter.go` (`checkTenterStart`) with `internal/tenting/tenting.go` (`declaredAccountDir`).
   - Under a policy that declares `account_dir`, every session start on an engine with no `TentAccountReader` (Codex) refuses.
   - The refusal's way forward says to start through "a session launch". That is the start that just refused, so the way forward is wrong.
   - The same Codex pane's revival and code run get Claude's account through `hubgeom.TentAccounts` instead, so the two paths disagree.
   - Evidence: `tenter.go` `checkTenterStart` calls `tentAccountReaderOf(engine)`, which gives nil for an engine without the reader, so `launchedTentAccount` returns nil and `declaredAccountDir` produces the refusal (diff 011, the `declaredAccountDir` hunk).

2. **LOW, design**, `internal/shuttleengine/rundir.go` (`findRunningRunByStrandName`).
   - The match is by strand name and `Outcome == running` only.
   - A record a crashed driver left at `running`, under a role name reed reuses (for example `ly:writer`), can be picked as the newest.
   - That gives a later code run of the same name the dead run's account. This happens when the live session has no `run.json` (an opened session), or when the stale record is newer.
   - Evidence: `rundir.go` line 398 of the new code; the `Outcome` comment at `rundir.go:113-118`, which says the sentinel stays until `finalize` runs.

3. **LOW, design**, `internal/shuttleengine/rundir.go` (`findRunningRunByStrandName`).
   - A run directory with no `run.json` (`!ok`) is counted as unreadable.
   - So a code run from a session with no running run refuses with "could not be read … repair or remove each damaged run.json" when the file is absent rather than damaged. One example is a run directory caught between `mkdir` and its record being written.
   - Evidence: the new code's `if err != nil || !ok { unreadable++ }` (diff 008).

4. **LOW, design**, `internal/shuttleengine/tentingrestart.go` (`TentingChanged`).
   - The new `engineFor` failure is returned without context. An unresolvable engine fails the tenting check with a bare lookup error that names neither the strand nor a way forward. Every other error in the function is wrapped with the strand.
   - Evidence: diff 009, the `engine, _, err := r.engineFor(state); if err != nil { return false, err }` hunk.

**Tool calls**

1. grep of `registeredAccounts`' `configDir` source and of `RunState.CreatedAt` writers. The context lacked whether registered account directories are area-aware (needed for `NextTentAccount` inside an area) and `CreatedAt`'s format (needed for the newest-wins string comparison).

I created no throwaway repositories.
