```yaml
lens: walkthrough
outcome: reported
```

Task: walkthrough lens over the lym-peer-mesh decision record. I ran one concrete case through each decision's mechanism, step by step.

**Walkthrough list**

- D1, Neve approves Septim (farm user) and OSL46 (own user) from their offers: **not met**. For Septim, nothing puts Neve's per-peer key into the farm user's `authorized_keys`. For OSL46, the record works only if the offer carries a field D2 does not list (F4).
- D2, OSL46 offers to Neve, where Neve signs and OSL46 pins Neve's key: **met**. The token carries no own-user flag, which matters to D5 (F4).
- D3, a Neve hub with only `gate.farm.ssh=lymfarm@septim` and no `lym peer` run on either machine: **not met**. D1's sender-side gate keeps the run off Septim, and the D1/D3/D4 criterion asks for both outcomes (F1).
- D4, Septim takes Neve's lease after the operator runs `lym peer approve neve --hubs … --slots 2`: **met** for the policy file once the setup script has made its directory. The login is not met (F2).
- D5, OSL46 runner dials Neve and asks for two Neve hubs through the forced command: **not met** (F3, F4, F5).
- D6, an OSL46 own-user server opens its RAM root, then a runner masks `$HOME`: **not met**, because the RAM root has no reachable location (F6).
- D7, OSL46 Go hub with `keep-off go` and peers `[septim, neve]`, both down: **met**. The run fails with the way forward; barred tiers, `local`, and the switch being off all run here.
- D8, a Septim watch window and a Neve hub view row for OSL46's run: **met**.
- D9, deploy on Neve, then a release over Neve→OSL46 and OSL46→Septim: **met** for servers. On a farm-user machine the operator's own `lym` gets no release (F7).
- D10, docs: **met**.

**Findings**

F1 — MEDIUM, design. `decision-record.md` D3, against D1 and the D1/D3/D4 acceptance criterion.
- **Summary:** under the carry-over, Neve's D1 record approves no Septim. D1 says "a sender offers a run only to a peer its own record approves", so a hub paired through `gate.farm.ssh` alone stops running on Septim. D3 says it "goes on running there with no config change".
- **Evidence:** decision-record.md:31 (D1 sender rule); :66–67 (D3 carry-over is server-side only); :195–197 (the criterion asks for "each missing approval … keeps the run off the peer" and "a hub paired through `gate.farm.ssh` alone runs on that farm as before").
- **Fix:** D3 states that the carry-over also stands in for the sender's approval, and how far that reaches.

F2 — MEDIUM, design. D1/D4/D5, farm-user mode.
- **Summary:** no step authorizes a newly approved sender's per-peer key for the farm user, so the link never goes live from the approvals alone.
- **Evidence:** the farm user's `authorized_keys` is written only by the root setup script. The sender side renders that script from its farm-machine record's single `Key`, through `machineSetupKeys` and `writeFarmMachineSetup` (internal/gatecli/farmmachine.go:30–41, 76–105). D1 makes a separate key per peer (decision-record.md:30), and D5 logs in with it (:93).
- **Fix:** name the script, the machine it is written on, and the key it carries.

F3 — MEDIUM, design. D5.
- **Summary:** the record says one outbound session per sender, but the forced command reads one hub per session. A sender with two accepted hubs then gets only one listener relayed.
- **Evidence:** decision-record.md:95 ("an outbound SSH session to each sender"); :96–98 ("reads the hub the session asks for … starts that hub's listener").
- **Fix:** say one session per accepted hub, or have the relay serve several hubs.

F4 — MEDIUM, consistency. D2 against D5.
- **Summary:** D5 writes the forced-command line "only for a peer whose offer says it serves in own-user mode". D2's token lists no such field.
- **Second gap:** own-user mode starts only on `serve on --own-user` (D4). An offer made before that, or a later switch of mode, leaves no line, and nothing names re-offering as the way forward.
- **Evidence:** decision-record.md:50 (token contents); :82 (D4); :107 (D5 bound).
- **Fix:** add the field to the token and state what a later mode change requires.

F5 — MEDIUM, design. D5's relay check.
- **Summary:** the relay refuses a hub "that the sender's record does not approve for it". The sender's record per D1/D4 holds the hubs this machine accepts *from* the peer, which is the serving direction, not the sender's own hubs.
- **Effect:** read as written, the check tests Neve's hub against the list of OSL46 hubs Neve runs. The sender-side per-hub approval is `gate.farm.peers` (D3).
- **Evidence:** decision-record.md:29 ("what D4 says this machine accepts from it"); :78 (D4 per-peer hubs); :97 (relay check).

F6 — MEDIUM, design. D6, the RAM root of an own-user server.
- **Summary:** `openRAMRoot` does `MkdirAll` on `lymdirs.FarmRAMRootDir`, which is `/srv/lf`. The operator's user cannot create that directory: a user namespace grants no write on host root-owned directories, and OSL46 has no root step.
- **Effect:** the RAM root needs a directory the operator owns. A path under `$HOME` is then hidden by D6's own home mask, and `/tmp` is masked as well. So D6's end state, that a run "sees … its own tree, toolchain and stores", is not reached as written.
- **Evidence:** internal/lymdirs/dirs.go:592–595; internal/farmserve/ramroot.go `openRAMRoot` (`os.MkdirAll(dir, 0o755)`); internal/farmserve/launch.go:46 (Masks include `/tmp`, `/var/tmp`, `/dev/shm`); decision-record.md:113–115.
- **Fix:** D6 names where the RAM root lives in own-user mode, and that it lies outside every mask.

F7 — LOW, design. D9 on a farm-user machine.
- **Summary:** releases over the link reach the farm user's install only. The operator's `lym` on that machine never receives one, though it writes D4's policy file and runs `lym farm watch`.
- **Effect:** this misses D9's purpose that "every linked machine runs the same lym".
- **Evidence:** decision-record.md:84 (operator verbs write the policy file); :148 (watch window); :156; PATTERN-lym-release.md:21–23 (the farm swaps its server only).

Tool calls:
1. Read `internal/gatecli/farmmachine.go` lines 28–50 and 76–105, and grepped `lymdirs` for the RAM root directory. My context had only the function list, not the key fields or how the setup script authorizes keys, and not the RAM root's path.

I created no throwaway repositories.
