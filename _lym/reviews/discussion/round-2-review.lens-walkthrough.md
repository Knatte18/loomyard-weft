```yaml
lens: walkthrough
outcome: reported
```

**Walkthrough list** (each Decision, the case used, whether its purpose is met)

- D1: `tools/deploy` builds `./cmd/lym` from the root with the `replace` to `./lymnet`, and `go install …@version` is never used. Met.
- D2: a gate-side package (`gateslot`) imports the module's farm types while the farm layer imports nothing of lym, so no cycle forms. Met.
- D3: a farm-only machine runs the hub facts reader, finds no hub and offers none. A hub machine offers its farm-enabled hubs. The reader works as described; the end state of the approval is not met (W2).
- D4: the module's own owner packages, and the version check against lym's `go.mod`. Met.
- D5: a test re-executes its own binary as a farm server. `restartAs` re-execs it with a bare `serve` argument, and the helper-role variable is dispatched ahead of the positional-argument refusal. Met.
- D6: the sshd wrappers set the helper role and exec the test binary inside the container root. Met.
- D7: `lym gate test ./lymnet/<pkg>` runs inside the module, and the farm run provisions dependencies from each `go.sum`. Met.
- D8: case is an upgraded WSL farm whose policy was written without keys. The peer setup script's keys check fails and names `lym peer start`, which rewrites the policy with each peer's key from the record; the rerun then writes the drop-in. sshd runs the wrapper as the farm user, the wrapper checks `%u` and prints the policy's lines. Met.
- D9: case is a fresh WSL farm. The Windows script creates the farm user, then runs `lym peer start` as the operator, which writes the peer setup script. Root runs that script; it installs and checks the farm user's `lym` only through `runuser`, and the drop-in follows. Met.
- D10: case is the Windows logon task reusing today's keeper window and address read. These run `wsl -u root`, which conflicts with "runs nothing inside the distribution as root" (W3). Own-user unit: `ErrRestart` makes the inner process exit, and the outer process `syscall.Exec`s the installed `lym` under the same pid, so the unit's main process stays. Met.
- D11: case is a plain Linux (non-WSL) machine with a farm user. The port defaults to 2222, and the drop-in's lone `Port 2222` moves the machine's sshd off port 22 (W1). The WSL case (exception run, then the run with the farm user) is met.
- D12: case is a hub machine H dialling a WSL farm F at F's host tailnet address. F's offer leaves out the host, and H fills in the address it dialled. Met.
- D13: case is H trusting release key K while F trusts none. Both codes are computed over K, and F pins K on its yes. Met.
- D14: case is an approval that raises one peer's cap. The server's next lease reads the policy sum. Met.
- D15: case is a serve-only farm with no orch. The operator runs `lym peer start` there, as D11 already assumes. Met.
- D16: the operator's `lym` takes a verified release from the peer service. The farm user's server takes it only at the next root step, which the follow-up task owns. Met.
- D17 and D18: no mechanism to run. Met.

**Findings**

**W1 — MEDIUM, design** — `_lym/discussion/decision-record.md:293-294` (D11)
- Summary: D11 defaults the SSH port to 2222 on every farm-user machine. On a non-WSL Linux farm-user machine, the root-written drop-in then makes sshd listen on 2222 alone, which silently ends SSH on port 22 for the operator's own logins.
- Evidence: `internal/peerengine/setup.go`, where `sshdDropInText` writes `"Port " + port` into the drop-in that `renderSetupScript` installs. A `Port` line in a drop-in replaces sshd's default of 22 (sshd_config(5): the default is 22, and multiple `Port` lines are permitted).
- Fix: default to 2222 only in a WSL distribution, where the Windows port proxy carries the port, and to 22 on any other machine.

**W2 — MEDIUM, design** — `_lym/discussion/decision-record.md:96-97` (D3) and `:361` (D13)
- Summary: after one start step and one approval, a hub's runs still don't reach the new farm. A hub links a peer only when its `gate.farm.peers` names that peer, and that is a hub config write from the prime. The record never says whether an offer lists hubs whose `gate.farm.peers` doesn't yet name the other machine, nor names the write as a step.
- What this breaks: if offers list only the hubs that name the peer, the first approval opens nothing, and "a hub added later asks for its own approval".
- Evidence: `internal/peercli/link.go:79` (`admits`) and `:189-190`, which refuses with the way forward `lym config gate --set 'gate.farm.peers=…'` from the prime.
- Fix: state which hubs an offer and an approval list with respect to `gate.farm.peers`. Either have `lym peer join` and the approval name the `gate.farm.peers` write as a step, or have the approval show farm-enabled hubs that don't yet name the peer.

**W3 — LOW, consistency** — `_lym/discussion/decision-record.md:248-253` (D10)
- Summary: D10's logon task opens the existing `lymfarm SSH` keeper window and repoints the ports at WSL's current address. Today both of those steps run as root inside the distribution, while D10 says the task runs nothing there as root, and the D9/D10 tier0 criterion asserts it.
- Evidence: `internal/gatecli/farmssh.go:258` (`wsl.exe -u root -e sleep infinity`) and `:263` (`wsl -u root -e hostname -I`).
- Fix: state that the keeper and the address read run as the operator's user.

Tool calls:
1. Grepped `internal/peercli`, `peerengine` and `gatecli` for `gate.farm.peers` writers, and `man sshd_config` for `Include`. My context lacked how a hub links a peer after approval, and how sshd treats a directive in an included file.

I created no throwaway repositories.
