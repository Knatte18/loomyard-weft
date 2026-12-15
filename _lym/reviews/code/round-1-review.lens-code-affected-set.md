```yaml
lens: code-affected-set
outcome: reported
```

Per-change affected set:

- **`pairedFarmDestination`: a record with no `ssh` field now gets a destination built from its directory name** (`farmmachine.go:181`).
  - Covered by the diff:
    - its own doc comment (`farmmachine.go:160-166`).
    - the caller `pair.go:206-215`. The name-derived value still goes through `CheckFarmSSH`, then `resolveSSHTarget` (`farmssh.go:131`), which refuses any user other than the farm user. The derived user is always `lymdirs.FarmUserName`, so it passes.
    - the caller `joinFarmInBackground` (`farmssh.go:722`). Its doc changed from "keeps" to "names".
    - tests: `farm_test.go` gains the older-record and IPv6 cases. The existing assertions on the refusal message still hold.
    - the `lym gate farm pair` help (`pair.go:91-92`) says "takes the destination of the one farm machine this machine is paired with". That is still true.
    - `docs/gate-farm.md` and `docs/overview.md` never state the rule that only a kept destination counts, so they stay correct.
  - Left stale by the diff:
    - the farm doc `internal/gatecli/farmdoc.go:14-15` and `:96`.
    - the `farmcore` join docs `internal/farmcore/listener.go:43` and `:50-51`.
- **`joinFarmInBackground`: a background pairing is now due for an older record.** The set is the `farmcore.JoinFacts` and `JoinDue` docs and `farmdoc.go:96`. Neither is updated; see findings 1 and 2.
- **New `nameDestination` and `farmMachineNamePattern`.** They have no callers outside the diff. They copy `farmMachineDirChars`' character class (`farmmachine.go:46`) without referencing it, which is an informational note, not a finding. `pickFarmMachine` and `host()`/`port()` in `farmthrottle.go` are unaffected.
- **`farmMachine.SSH` field doc** (`farmmachine.go:34`, "empty in a record written before it was kept"): still true. The `lymdirs.FarmMachineRecordName` doc (`dirs.go:486-487`) also stays true.
- **PATTERN / rules:**
  - No PATTERN change is declared for this round, so "Declared PATTERN changes landed" raises nothing.
  - `PATTERN-gate-farm` (only the farm user) still holds, because the derived destination always logs in as `lymfarm`.
  - No stencil is touched.
- **Commit messages:** the range holds one commit. It has a `Root-Cause:` trailer and no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed: the diff widens no test assertion.

Findings:

1. **MEDIUM, consistency.** `internal/gatecli/farmdoc.go:14-15, 96`. The farm doc still says pair takes "the destination the farm machine's record keeps" and "refuses when no record, or more than one, keeps a destination". It also says the background pair runs "once one farm machine's record keeps its SSH destination".
   - Since the diff, a record that keeps no destination still names one through its directory name. These three sentences now misstate the behaviour the diff changed.
   - Evidence: `farmdoc.go:14`, `:15`, `:96` against `farmmachine.go:181`.
   - Fix: say that the destination is the one the record keeps or, for a record that keeps none, the one its directory name carries. Change "keeps" to "names" on lines 15 and 96.

2. **LOW, consistency.** `internal/farmcore/listener.go:43, 50`. The doc of `JoinFacts.MachinePaired` and of `JoinDue` says a farm machine "keeps its SSH destination". The diff fed `MachinePaired` from `pairedFarmDestination`'s new rule and rewrote the matching phrase in `joinFarmInBackground` (`farmssh.go:710`) for this reason, but left these two.
   - Evidence: `listener.go:43`, `:50` against `farmssh.go:710, 722`.
   - Fix: "names its SSH destination" in both places.

I created and removed no throwaway repository.

Tool calls:
1. grep for the refusal phrase and record names across Go and docs, plus `pair.go:80-100`: I needed the help text and the list of docs and tests outside the files the manifest held.
2. grep of `farmdoc.go`, `lymdirs/dirs.go`, `run.go`, `farmcore` and `docs/`/`pattern/` for the destination and join wording: I needed the docs that describe the changed rule and the `JoinDue` contract.
3. `farmdoc.go:8-17, 93-98` and a grep of `gate-farm.md`/`overview.md`: I needed the exact stale sentences and the user docs' pairing wording.
4. `docs/gate-farm.md:18-26, 138-148`: I needed to confirm the user doc does not state the record-only rule.
