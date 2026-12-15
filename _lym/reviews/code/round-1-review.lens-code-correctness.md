```yaml
lens: code-correctness
outcome: reported
```

Code-correctness lens: I traced each function and branch the diff adds or changes, step by step with concrete inputs.

**Per function or branch: the case I ran, and the result**

- `farmcore.MayJoinFarm`: ran the hub/plain/farm-on/listen combinations. All correct.
- `farmcore.JoinDue`:
  - The zero stamp gives `now.Sub(time.Time{})`, which saturates to the maximum duration, so a pairing is due. Correct.
  - A stamp exactly `JoinRetry` old is due. Correct.
  - A future-dated stamp gives a negative span, so none is due until the clock passes it. Correct by design; the integration test relies on it.
  - `MachinePaired` false: none due. Correct.
- `joinFarmInBackground`:
  - With no record, `pairedFarmDestination` errors, `MachinePaired` is false and it returns nil. Correct.
  - When `listPairedFarmMachines` fails on a ReadDir error, the error is swallowed into "not paired". Acceptable but silent.
  - With one record, a pairing is due: it does the tent check, `MkdirAll`, touches the stamp, then starts the detached verb. Correct.
  - If `LymBinary` fails after the stamp is touched, there is no retry for `JoinRetry`, and the warning is logged. Acceptable.
  - Two concurrent gate calls both read an old stamp and both start `pair`: wrong result (F3).
- `startDetachedFarmVerb`:
  - A log over the cap opens with `O_TRUNC`. Correct.
  - The directory exists in both callers: `MkdirAll` in the join path, `ensureFarmListener` before the start path. Correct.
- `startFarmInBackground` refactor: the behaviour is unchanged.
- `pairedFarmDestination`:
  - 0 records, 1 record and 2 records: correct as coded.
  - A record whose hubs have all moved elsewhere still keeps `SSH`, so it counts as paired: wrong result (F1).
  - The only record unreadable: it reports "no farm machine records its SSH destination", which misreports the cause (F4).
- `writeFarmMachineSetup`:
  - First pairing with a nil `Packages` map: initialised. Correct.
  - A legacy record with `Keys` for hubs A and B: `Keys` becomes nil and `Key` becomes this machine's key. Correct, since every hub offered the same key.
  - A hub that moves to another farm machine: its packages are dropped from the old record, but `SSH` and `Key` are kept, which feeds F1.
  - Packages nil: `{"hub":null}` decodes with the key present, so `listsHub` stays true. Correct.
- `machineSetupKeys`:
  - `Key` empty and `Keys` empty gives nil keys. Correct, and the state is unreachable after a write.
  - An invalid `Key` is refused naming "this machine". Correct.
  - A duplicate across `Key` and `Keys` is deduplicated. Correct.
- `updateFarmMachine` without the `Keys` init: `delete` on a nil map is a no-op. Correct.
- `listsHub` and `requestPairedBarRefreshes` now reading `Packages`: legacy records list the same hubs in `Packages`. Correct.
- `runFarmPair`:
  - `--ssh` empty and `gate.farm.ssh` empty with one record: it takes the record's destination, passes `CheckFarmSSH`, writes it to the machine layer and pairs. Correct.
  - With no record, it refuses with the combined message. Correct.
  - `--ssh` empty with `gate.farm.ssh` set: the record is not consulted. Correct.
  - `UserStateDir` failure is now refused earlier. Same outcome.
  - When run detached with `lacking > 0`, pair still starts the farm, and the only instruction to rerun the setup script goes to `join.log` (F2).
- `run.go` branch: `MayStartListener` false and `MayJoinFarm` true leads to the join; an error is only a warning. Correct.

**Findings**

- **F1 — MEDIUM, design.** Location: `internal/gatecli/farmmachine.go:147` (`pairedFarmDestination`), together with the other-machine update at `farmmachine.go:133-136`.
  - Summary: a farm machine record that no hub is paired with any more still counts as paired. After a hub moves to another farm machine, or its hubs are removed, two records keep an SSH destination. From then on every hub's background join, and `pair` without `--ssh`, are refused for good.
  - The way forward the refusal names (`pair --ssh <destination>`) does not clear the other record's `ssh`, so following it does not end the refusal.
  - Evidence: `farmmachine.go:133-136` drops only `Packages[hubPath]` and `Keys[hubPath]`, keeping `SSH` and `Key`. `farmmachine.go:160-162` counts any record with `SSH != ""`. `farm_test.go` (diff lines 91-96) asserts "2 farm machines are paired" for a first record whose hubs b and a are both gone.
- **F2 — MEDIUM, design.** Location: `internal/gatecli/farmssh.go:716-737` (`joinFarmInBackground`), with `pair.go:315-317`.
  - Summary: a background join for a hub whose packages the farm machine lacks rewrites the setup script with the union. Pair still starts the farm (`pair.go:322`). The one notice that the operator must rerun the script on the farm machine goes only to `join.log`, and the gate call never surfaces it.
  - Effect: the hub's farm runs then go to a farm machine that lacks its packages, which falls short of "a hub only adds the packages its gate needs" taking effect.
  - Evidence: `pair.go:315-317` (`setupLine` for lacking packages); `pair.go:322-335` start the farm whenever `probeErr == nil`; `farmssh.go:681-704` sends all output to the log.
- **F3 — LOW, design.** Location: `internal/gatecli/farmssh.go:721-736`.
  - Summary: the stamp is read and touched with no lock, so concurrent first gate calls in an unpaired hub each start a detached `pair`.
  - Each pair picks its own free port (`pair.go:272`, `held` false) and writes `gate.farm.listen`. The listener start reloads the config, so the listener ends up consistent with the last write.
  - However, the earlier pair still hands the farm a pairing built from its in-memory `cfg.Farm.Listen` (`pair.go:328`). The farm is then told to dial an address no listener serves.
  - Evidence: `farmssh.go:721-736` has no lock around the stamp read and touch; `pair.go:262-283` and `pair.go:328`.
- **F4 — LOW, design.** Location: `internal/gatecli/farmmachine.go:156-159`.
  - Summary: an unreadable record is skipped at Debug level. When it is the only record, the refusal says no farm machine records a destination, and its way forward (`pair --ssh`) hides the real cause: a corrupt `machine.json` to remove.
  - Evidence: `farmmachine.go:156-159`, `168-170`.

Tool calls:
1. grep and `sed` of `internal/gatecli/farmssh.go` 740-770, plus `FarmStartLockName` callers: to compare the background start's locking with the join's. My context had the diff of that function but not how its lock is taken.

I created no throwaway repositories.
