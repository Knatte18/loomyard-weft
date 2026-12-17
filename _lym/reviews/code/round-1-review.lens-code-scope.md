```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I mapped each change in the diff to the goal point that asks for it, and each goal point to the changes that build it.

**Decisions.** The decision record holds only its board entry under `## Goal`. It has no `Added after Discussion` entries and no `## Rulings`.
- G1: the setup script registers a Task Scheduler task. The task runs at startup whether or not a user is logged on, replaces the keeper window, keeps WSL up, and points the port proxy and firewall rule at WSL's current address.
- G2: a rerun updates that task in place and stops an old keeper window, so one keeper runs.
- G3: the script's closing line and `docs/gate-farm.md` say the farm comes back after a reboot with no window. The text saying nothing starts the farm at boot is dropped.
- G4: the docs say in one line that a disk asking for a PIN at boot still needs the operator.
- G5: the existing render test in `internal/gatecli` is extended with the task's registration and the proxy step, with no new test file.

**Per change: the decision it traces to**
- C1, `internal/gatecli/farmssh.go`: adds `farmPointPortCommand` (taken out of the old step 6, now throws), `farmKeeperCommand`, `encodePowerShellCommand`, the `{point}`/`{keeper}` fills in `renderFarmSetupScript`, and step 7's `Register-ScheduledTask` with `-AtStartup`, S4U and `Start-ScheduledTask`. The keeper window's `Start-Process` is gone. Traces to G1.
- C2, `farmssh.go` step 7: the prelude runs `Stop-ScheduledTask`, stops `Win32_Process` entries for the `cmd.exe` window and `wsl.exe ... sleep infinity`, then registers with `-Force`. Traces to G2.
- C3, `farmssh.go`: step 5 cleans up old logon tasks and no longer matches by title. It moves from old step 8 to step 5, and hibernation moves to step 8. Forced by C1, since the `lymfarm SSH` title now names the task step 7 keeps.
- C4, `farmssh.go`: the header `rem` lines and the `Ready` line now say the task keeps the farm up from every boot. Traces to G3.
- C5, `docs/gate-farm.md`: drops "again after a reboot or after its `lymfarm SSH` window was closed" and the "Nothing the script writes starts the farm at boot" paragraph, and describes the task. Traces to G3. The PIN line traces to G4. The step list's reordering and the `lymfarm watch` "beside `lymfarm SSH`" edit are forced by C1 and C3.
- C6, `internal/gatecli/pair.go`, `internal/gatecli/farmdoc.go`, `internal/lymdirs/dirs.go`, and the `farmssh.go` doc comments (`farmSetupTitle`, `farmSetupScript`): rerun-after-reboot and keeper-window text that C1 made stale. Forced by C1.
- C7, `internal/gatecli/farm_test.go` `TestRenderFarmSetupScript`: asserts the registration, stop and start, and the `{point}`/`{keeper}` placeholders. It decodes the keeper and checks its proxy and firewall step. The no-task assertion is removed. Traces to G5, in the same test with no new file.

**Per decision: the changes that build it**
- G1: C1.
- G2: C2.
- G3: C4 and C5.
- G4: C5.
- G5: C7.

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point is built. The commit carries no `Pattern-Departure:` trailer, and none is needed.

Tool calls: none; my context already held everything this lens needed. I created no throwaway repositories.
