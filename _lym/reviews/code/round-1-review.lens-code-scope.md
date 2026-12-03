```yaml
lens: code-scope
outcome: reported
```

**Decisions** (record `## Goal` board entry; no `Added after Discussion` entries):
- G1 Operator runs ONE script on Septim; lym on Neve does all the rest over SSH, starting the farm included.
- G2 When Septim's WSL answers over SSH lym may use it as the farm; otherwise the gate runs on Neve.
- G3 Sleep/wake need no handling (operator shuts Septim down).
- I1 lym ships the Septim script; `lym gate farm pair` prints or writes it.
- I2 lym installs or updates `lymfarm` in the distro over that SSH and starts it there; no desktop shortcut or paste.
- I3 lym starts it when the gate wants the farm and Septim answers, and finds a farm already running.
- (Done by hand, what the script does: vmIdleTimeout=-1, systemd, sshd on 2222 with Neve's key for root, minimized keeper window, port proxy + firewall rule, logon task; NAT kept.)

**Per change → decision**
- C1 `gate.farm.ssh` key (gateslot config.go, keynames.go, template.yaml, doc.go, config_test rows) → G1/I2 (the SSH destination lym reaches).
- C2 `pair --ssh`, resolve destination, take public key, write setup script, start over SSH (gatecli/pair.go) → I1, I2.
- C3 Setup script `farmSetupScript` (gatecli/farmssh.go:454-483) → I1 + Done-by-hand list. Goes beyond the hand list with `swap=0`, `[automount]`/`[interop]` off, `powercfg /hibernate off`, `networkingMode=nat`, `PasswordAuthentication no` — all but the last are the farm requirements the base `docs/gate-farm.md` made hand steps, so G1 ("ONE script … all the rest") covers them; see F2 for the last.
- C4 `lym gate farm start` + `startFarmOverSSH` + `renderFarmStartProgram` (farmssh.go) → I2, I3 (farm-connected check and start script's handoff cover "finds a farm already running").
- C5 Background start from gate calls: `startFarmInBackground`, `farmStartDue` (farmssh.go), call in run.go:191 → I3, G2.
- C6 `runproc.RoleFarmStarter` (record.go, end.go, doc.go, end_test row) → forced by C4 (PATTERN-child-processes registration).
- C7 `lymdirs` constants (start lock/stamp/log/setup script/log suffix) → forced by C2/C4/C5 (PATTERN-lym-files).
- C8 Reworded way-forward texts in farmserve and farmlisten; removal of `farmwire.WSLAsRoot` and `renderPairCommand` → forced by I2 ("no desktop shortcut or paste").
- C9 `writeListenAddress` → `writeMachineKey` → forced by C1 (two call sites now).
- C10 Docs (docs/gate-farm.md, docs/overview.md, gatecli/doc.go) → forced by C1–C5.
- C11 Test changes (farm_test.go, pair_integration_linux_test.go, farmrun_integration_linux_test.go) → forced by C2–C5.
- G3 is honoured in docs ("needs no other handling" replacing the never-sleep instruction, 001-docs.diff:113-114).
- Unrequested scope: none beyond F2. No `Pattern-Departure:` trailers in range.

**Per decision → changes**
- G1: C1, C2, C3, C4, C5 (partly; see F1).
- G2: C5.
- G3: C10 (no code needed).
- I1: C2, C3.
- I2: C2, C4, C8. The binary itself travels by the start script's fetch from the listener, not over SSH; the start that installs/updates it is delivered over SSH, so I judge the intent (no hand install, no paste) built — no finding.
- I3: C4, C5.
- Done-by-hand list: C3 covers every item.

**Findings**

1. F1 — LOW — scope — `docs/gate-farm.md` ("Two `.wslconfig` settings stay the operator's own", 001-docs.diff:100-109) — The setup script leaves `memory=24GB` and `guiApplications=false` as hand edits of `.wslconfig` + `wsl --shutdown`, while G1 asks for ONE script with lym doing all the rest. Evidence: 001-docs.diff:100-109; farmssh.go:460 adds only networkingMode/vmIdleTimeout/swap.
2. F2 — LOW — scope — `internal/gatecli/farmssh.go:467` (step 3 drop-in) — The script writes `PasswordAuthentication no` into a global sshd drop-in, disabling password login for every user of the distribution; the entry asks only for "sshd on port 2222 with Neve's key for root" (`PermitRootLogin prohibit-password` already does that). Evidence: farmssh.go:467; decision-record `## Goal` "Done by hand" paragraph.

Tool calls: none. No throwaway repository created.
