```yaml
lens: code-affected-set
outcome: reported
```

**Per change — affected set and coverage**

- New machine key `gate.farm.ssh` (gateslot config/keynames/template/doc): ConfigSpec categories, decodeConfig, gateslot/doc.go, template.yaml, docs/overview.md, config_test rows — covered. **`internal/configreg/configreg_test.go:292` gate machine-key pin — not covered (F1).**
- Removed `farmwire.WSLAsRoot` / `renderPairCommand`: no code reference left; `TestRun` rows reworded with equal specificity; only `docs/research` measurement reports mention them — covered.
- Shortcut / pasted-command messages: farmlisten relay/state, farmserve connection/handoff/pairings:34/provision/scheduler/serve, state_test, serve_test — covered. **`farmserve/pairings.go:67` — not covered (F3).**
- Start script now runs detached under `setsid` with no console: **`startScriptRun`'s `stop()` comment and prompt still describe a window — not covered (F4).**
- New verb `lym gate farm start`: gatecli/doc.go, farm.go AddCommand, docs/overview.md, docs/gate-farm.md — covered.
- New `runproc.RoleFarmStarter`: record.go, doc.go, end.go `subjectPassSpared`, end_test row — covered; no other role list found.
- New lymdirs names (start.lock, start.at, start.log, lymfarm-setup.cmd, FarmStartLogSuffix): named only via lymdirs, under the hub's `.lym/farm` — covered (PATTERN-lym-files).
- New SSH spawns (`resolveSSHTarget`, `startFarmOverSSH`, `startFarmInBackground`): PATTERN-child-processes spawn logging, LymBinary, wait/reap — covered; **teardown logs — not covered (F5).**
- New test starting the start script: **PATTERN-test-isolation violation (F2).**
- Commit messages: no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers; none needed for this lens's checks. No declared PATTERN changes, so none owed.

**Findings**

- **F1 — BLOCKING — design — `internal/configreg/configreg_test.go:292`** — `TestModules_EveryTemplateKeyClassified` (tier0) still expects gate's machine keys `[farm.listen farm.tier_parallel slots tier_parallel]`; the diff's new `farm.ssh` machine key makes it fail. Verified: `lym gate test ./internal/configreg -- -run TestModules_EveryTemplateKeyClassified` → exit 1, `configreg_test.go:310: gate MachineKeys = [farm.listen farm.ssh farm.tier_parallel slots tier_parallel]; want [farm.listen farm.tier_parallel slots tier_parallel]`. The round's gate evidently did not reach this package, so this is not already-reported. Fix: add `"farm.ssh"` to gate's `wantMachineKeys`.
- **F2 — BLOCKING — design — `internal/gatecli/pair_integration_linux_test.go:316`** (subtest `TheSSHStartProgramStartsTheScriptInItsOwnSessionWithItsOutputInALog`) — starts the farm's start script via raw `exec.Command("bash")` + `setsid -f`; PATTERN-test-isolation says "A test starts a farm server or its start script only through `lymbin.StartFarm`". It runs outside StartFarm's namespace and cleanup, and the setsid'd process is never ended by the test. Evidence: pattern/PATTERN-test-isolation.md (Testkit, lymbin exemption bullet); internal/testkit/lymbin/farm_linux.go:22-40.
- **F3 — LOW — consistency — `internal/farmserve/pairings.go:67`** — warning still says "pasting a new `lym gate farm pair` command replaces it"; no command is pasted any more (pair hands the pairing over SSH). The diff reworded line 34 of the same file but missed this one.
- **F4 — LOW — consistency — `internal/gatecli/pair.go:474-477`** (`startScriptRun` `stop`) — comment says `stop` "keeps the window open until a key is pressed" and it prompts 'Press a key to close this window.' from `/dev/tty`; the diff now starts the script only under `setsid` with output to a log, so no window or tty exists — stale comment and prompt. Evidence: farmssh.go `renderFarmStartProgram` (`setsid -f bash … >>log`).
- **F5 — MEDIUM — design — `internal/gatecli/farmssh.go` `resolveSSHTarget` (`cmd.Output`) and `startFarmOverSSH` (`cmd.Run`)** — both wait on an `ssh` child but log no teardown/exit; PATTERN-child-processes: a code path that starts a process "logs its teardown wherever it waits for one". Only the spawn is logged (Debug/Info). Evidence: pattern/PATTERN-child-processes.md, Spawn observability para 2.

**Tool calls**
1. Grep across the tree for role/verb/key/wording references and `StartFarm` — context lacked callers/fixtures outside the diff.
2. Read configreg_test machine keys, pair_integration helper, lymbin.StartFarm doc, farmserve/pairings.go:60-70, overview/gate-farm mentions — definitions the grep pointed to.
3. Read configreg assertion + tier, and docs/gate-farm.md:87-100 — to confirm the exact-equality check and doc claim.
4. `lym gate test` of configreg's classification test — to confirm F1 fails on this tree.

No throwaway repositories created.
