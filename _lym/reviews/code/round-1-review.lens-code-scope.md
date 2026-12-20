```yaml
lens: code-scope
outcome: reported
```

**Decisions** (record holds a Goal alone; no `Added after Discussion` entries)
- G1: size the root from machine memory at mount time, less slots' need, 16 GB least.
- G2: operator override per machine via a peer or farm setting, read where the mount is made.
- G3: remount when setting or memory changes, without a hand-run script where lym can do it itself.
- G4: Windows setup text names the WSL memory the size and slots need, so `.wslconfig` fits.
- G5 (Done when): a machine with more memory mounts a larger root; gate status names root size beside free space.

**Changes → decision**
- C1 sizing rules: `peerengine/ramroot.go` (`RAMRootMB`, `MachineMemoryMB`, `SizeRAMRoot`, `RAMRootSlots`), `Dirs.MemInfo`, `netdirs.MemInfoFile`, `TestRAMRootSizing` → G1. `DefaultSlots` move from farmserve to peerengine (+ `peercli/approve.go` caller, `serve.go` removal, `TestDefaultSlots` removal) → forced by C1.
- C2 override: `Record.RAMRootMB`, `SetRAMRoot`, `lym peer ram-root` verb (`cli.go`, `ramroot.go`), peercli `doc.go` lines → G2.
- C3 own-user mount/remount: `MountOwnUser` MB, `ownUserRAMRootSize`, `Options.SizeRAMRoot`, `fitSize`/`warnUnfit`/`resizeTmpfs`/`sizeMB`, `pressure()` calling `fitSize` → G1, G2, G3.
- C4 WSL farm-user root: step 3 compute/rewrite fstab/remount, step 9 record size, `SetupRecord.RAMRootMB`, `ramRootSizeReason` in `LackingRootSteps`, `WindowsSetupRevision` 2, `RootSteps.Slots/RAMRootMB` passed by `Start` → G1, G3 (G3 allows a script where lym cannot remount without root).
- C5 step 1 `.wslconfig` `memory` + comment naming need → G4.
- C6 status: `QueueReport.RAMRootMB/RAMRootFreeMB`, `scheduler.report`, gatecli `farmStatusOf` `ram_root`, `status.go` help line, farmwire tag test → G5.
- C7 hold/busy texts name size (`pressureFacts`/`busyFacts.sizeMB`, `rootrules.go`, `weigh`) + scheduler test rows → G5 (hold reaches gate status via its `hold` field, so status names size beside free there too).
- C8 removal of `netdirs.FarmRAMRootSize`, its `lymdirs` alias, `serveOptions` least size → forced by C1.
- C9 `docs/gate-farm.md`, peerengine and farmserve `doc.go` lines → forced by C1–C6.

**Decision → changes**
- G1: C1, C3, C4. G2: C2 (read by C3, C4). G3: C3 (own-user), C4 (WSL farm-user via script). G4: C5. G5 status: C6, C7. G5 "larger root on more memory": built for own-user native Linux only; not for WSL — finding 1.

No change traces to no decision; no unrequested-scope finding.

**Findings**

1. BLOCKING — scope — `lymnet/peerengine/windowssetup.go:186-187` (`rootMB := RAMRootMB(0, steps.Slots, steps.RAMRootMB)`; `needMB := MemoryNeedMB(rootMB, steps.Slots)`) and step 1 at line 98 — G5's "more memory mounts a larger root" is not built for a WSL farm, the Goal's motivating case. Step 1 sets WSL `memory` to what the *least* root needs beside the slots (also where the key is missing), and step 3 then computes `MemTotal/1024 − runsmb`, which, since MemTotal sits below the configured memory, falls under `{least}` and clamps to 16384. On septim (64 GB host, 12 slots, no `memory` key) the script writes `memory=44GB` and the root stays 16 GB. An own-user WSL machine gets no Windows script and keeps WSL's default (half the host, 32 GB): 32768 − 28672 < 16384, root stays 16 GB too. In both WSL modes the root grows only if the operator hand-raises `.wslconfig` `memory` or sets `lym peer ram-root` — which `docs/gate-farm.md:517` states outright ("a larger value stays, and the RAM root grows with it"). Evidence: `windowssetup.go` render code (`rootMB`, `needMB`, `{wslmb}`/`{wslgb}`), step 3's `s=` arithmetic, `peerengine/ramroot.go` `RAMRootMB`; Goal's Why naming septim and "far more than its WSL uses". Fix: size step 1's memory need from host memory less a Windows reserve, not from the least root.

No other Goal point lacks a change. Native-Linux farm-user is not a case: only the Windows script mounts a farm-user root per `docs/gate-farm.md`.

Tool calls:
- grep `docs/gate-farm.md` and `lymnet/peerengine/doc.go` for RAM-root / outside-WSL lines — to settle whether a native-Linux farm-user root mount exists that the Goal would need sized; manifest lacked it.

No throwaway repositories created.
