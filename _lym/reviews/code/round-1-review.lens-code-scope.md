```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing the diff to D4, D5, D8 and the `Added after Discussion` entries, and back.

**Per change → decision**

| Change | Traces to |
|---|---|
| `farmwire` frames, messages, Hello fields, refuse-mode constants, doc (card 1) | D4, D5 |
| `lymdirs` previous-release dir and repin mark names | D4 (PATTERN-lym-files) |
| `farmlisten` release report, push, pin and refusal causes, `ReleaseDown` | D4 |
| `farmlisten` no longer sends its own `lym`; old-frames migration; `BuildDown` | D5 |
| `causeRefusal`, refusing waiting leases, `relay_linux_test.go` (card 9) | D5 (gate call runs on its own machine) |
| `farmserve` pin, release records, previous-release rule, refusals, repin | D4 |
| `farmserve` push intake and swap; `UpdateRequest` refused | D4, D5 |
| `farmserve` offer and fetch | D4 |
| Start script, `lym farm refuse-release` | D4, D5, and the entries "runs lym", "another handshake version", "no binary able to run the refuse mode" |
| `--repin`, `repin.go`, socket message, tent refusal | D4 |
| `releasekit`, installed-plugins contract test, broad and package tests | acceptance criteria 1 and 2 |
| `lymrelease.StoreKey` extraction | forced by `releasekit` |
| `lymrelease` `TestMain` git isolation, `buildOf` streaming | forced by the new tests |
| Changed warning, `--help` and doc comments | forced by the changes above |
| `docs/gate-farm.md`, `docs/overview.md` | D5, acceptance criterion 3 |
| Glossary lines | D8 |
| `PATTERN.md` line and background file | the final `PATTERN-lym-release` entry |

No change is unrequested scope.

**Per decision → changes**

- **D4:** built by the wire, listener, farm server, start script and repin changes above.
- **D5:** built, except the dev-build clause on the old-farm path (finding 2).
- **D8:** built; both lines match the record.
- **Farm runs `lym`:** built.
- **`PATTERN-lym-release` final text:** landed verbatim. The earlier shorter, withdrawn and redeclared entries are superseded by it.
- **Another handshake version:** built (`probe` status 3, `probe_release`, subtest).
- **No binary able to run the refuse mode:** built (`remove_stored`).
- **Listener-without-release start in `TestStartScript`:** built.

**Findings**

1. **LOW, scope.** `internal/farmserve/update_integration_linux_test.go`, step "second" of `TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn`.
   - The broad test never observes the state between the repin and R3's arrival.
   - Acceptance criterion 2 asks that "a repin drops the stored release signed by the old key, so the farm offers nothing until a release signed by the new key arrives". Card 5 step 6 adds that the release directory no longer holds R1 and the first receiver is offered nothing before R3 is pushed.
   - The second listener joins with the repin mark and R3 already held, and the test's first wait is `farmHolding(r3Build, 30)`.
   - The receiver checks run after R3 is running, so a farm that kept and offered R1 after the repin could still pass.
   - The drop alone is held at tier0 by `TestFarmReleaseRecords/ARepinToAnotherKeyDropsTheOldKeysRecords`.
   - Evidence: the diff's `signed3 := release(second, 30, r3, commit)` block in `009-internal-farmserve-part4.diff`, and `_lym/plan/05-farm-offers-release.md` step 6.

2. **LOW, scope.** `internal/farmlisten/update.go`, `hub.update`, the branch for a farm without `Releases`.
   - A dev-stamped listener facing a farm from before this change is told "this machine holds no verified release", not that its `lym` is a dev build.
   - D5 says: "A listener whose `lym` is dev-stamped neither installs nor pushes (D6), and its down reason names the dev build".
   - This branch never reads `Release.Production`. Only `hub.report` does, so it also sends the old frames if `heldRelease` succeeds for a dev-stamped listener. That can only happen if the on-disk `lym` was replaced under the running process, since `Lym` is `selfexec.LymBinary` (`internal/gatecli/farm.go`, `farmReleaseMachine`).
   - Card 2 words this branch's cause as "holds no verified release" without the dev case, so the diff follows the card and departs from the record.
   - Evidence: `005-internal-farmlisten-part2.diff`, `update` versus `report`'s `lacking` switch.

Outside my lens: in `startScriptRun`, `probe_release "$server"` returns an ordinary failure when the installed server file is absent, so the release is recorded as refused without ever being probed. This is for the correctness lens.

**Tool calls**

1. `sed` of `internal/gatecli/farmssh.go` `runFarmStart` and `grep` of `farmReleaseMachine` in `farm.go`: the diff showed neither the unchanged middle of `runFarmStart`, which could have skipped `AskRepin`, nor what `Release.Lym` and `Production` are.
