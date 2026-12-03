---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: Step 3 now runs systemctl daemon-reload, and when ssh.socket is enabled stops ssh and restarts the socket before enabling and restarting ssh, then checks with ss that the port listens; the is-enabled test is the better guard than the proposed systemctl cat.
  - id: F2
    status: resolved
    answer: The subtest starts bash with the start program through lymbin.StartFarm and waits on it before polling the log.
  - id: F3
    status: resolved
    answer: runFarmPair keeps the not-started message only for errFarmUnreachable and refuses on any other start error, naming the written setup script.
  - id: F4
    status: resolved
    answer: sshRefusal tells a failed host key check and a refused login, matched on ssh's own bracketed text, from an unreachable machine, each with its own way forward, and neither wraps errFarmUnreachable.
  - id: F5
    status: resolved
    answer: Every wsl, powershell and powercfg step sets failed on a non-zero errorlevel, step 3 is chained with && and ends in the listen check, step 5 exits 1 on an empty address, and the script ends with Setup failed or Ready.
  - id: F6
    status: resolved
    answer: isolatedSSH wraps the installed ssh with -F on an empty config and without SSH_AUTH_SOCK, and sshHome, sshPairing and TestFarmPair put it first on PATH; -F also drops /etc/ssh/ssh_config.
  - id: F7
    status: resolved
    answer: Both ssh children now log their end beside their spawn.
  - id: F8
    status: resolved
    answer: pair takes the start lock with the blocking lock.AcquireWriteLock around startFarmOverSSH, and the background start's TryAcquire answers that another start runs.
  - id: F9
    status: resolved
    answer: TestNewFarmPairing asserts the whole pairing from literals, token hex, digest and candidates carrying the listen port, with loopback left out.
  - id: F10
    status: resolved
    answer: Step 1 casts the read to string, so an empty .wslconfig reads as an empty string.
  - id: F11
    status: resolved
    answer: Step 5 removes each lymfarm SSH firewall rule of another port and that port's 0.0.0.0 proxy before it adds the current one.
  - id: F12
    status: resolved
    answer: The non-root refusal builds the destination with net.JoinHostPort.
  - id: F13
    status: resolved
    answer: pair writes gate.farm.ssh only after resolveSSHTarget and sshPublicKey succeed.
  - id: F14
    status: resolved
    answer: Both the refusal and the warning now say to stop the server as root, then run lym gate farm start.
  - id: F15
    status: resolved
  - id: F16
    status: resolved
    answer: stop() no longer reads the terminal, and lymfarm's holdWindow is gone with its callers.
  - id: F17
    status: resolved
    answer: The drop-in holds Port and PermitRootLogin prohibit-password alone, and docs/gate-farm.md says other users' password login stays as the distribution sets it.
  - id: F18
    status: resolved
  - id: F19
    status: resolved
  - id: F20
    status: resolved
    answer: The log is opened with O_TRUNC beside O_APPEND once it passes farmStartLogCap.
  - id: F21
    status: resolved
---

Round 2 is incremental, so it raises a new finding only at BLOCKING and only on a changed hunk.
The diff turned up no BLOCKING defect.
`go vet` passes on `internal/gatecli`, `cmd/lymfarm`, `internal/farmserve` and `internal/gateslot`.
`ssh -G` on this host resolves `ssh://root@127.0.0.1:2222` to user `root`, host `127.0.0.1` and port `2222`, with the identity files under `~`, as `parseSSHConfig` expects.

## Focus verdicts

- **sshd on the destination's port.**
  Not a defect.
  After a first run that has just turned systemd on, line 178's `wsl --shutdown` runs before step 3.
  Step 3 then boots the distribution under systemd and runs `daemon-reload`, which makes the socket generator re-read the drop-in's `Port`.
  When `ssh.socket` is enabled, it stops `ssh` and restarts the socket.
  It then enables and restarts `ssh` and checks with `ss` that the port listens.
  A distribution without socket activation skips the socket branch and restarts `ssh` on the new `Port`.
  A re-run overwrites the drop-in and repeats the same sequence, so a changed port is picked up as well.
  The flag file sits on WSL's tmpfs `/run`, so a `wsl --shutdown` clears it.
  Not verified inside a WSL distribution.
- **Silent failure and leftover state.**
  Not a defect.
  Each step sets `failed`, and a failed step prints `Setup failed` in place of `Ready`.
  Step 5 exits 1 on an empty `hostname -I`, and an empty `.wslconfig` reads as `''`.
  A re-run with another port rewrites the one drop-in, and step 5 removes the earlier port's proxy and firewall rule by the rule's display name.
- **SSH start failures.**
  Not a defect.
  An unreachable machine makes pair exit 0 with the not-started note, and `lym gate farm start` refuses, saying to check that the machine is on and has run the setup script.
  A changed host key and a refused key each make a refusal with their own way forward, from pair and from start alike.
  A failed install program makes a refusal saying to fix the cause on the farm machine.
  A resolve error makes a refusal saying to fix the destination.
  The background start writes each of these to `.lym/farm/start.log`.
- **Machine layer and lock overlap.**
  Not a defect.
  A refusal before resolve and key lookup leaves `gate.farm.ssh` unwritten.
  A later refusal leaves it written, together with `gate.farm.listen`, which is the intended state for a cause that running the setup script or the next start cures.
  pair's blocking acquire of `start.lock` and the background start's try-acquire never run two SSH starts at once.
- **PATTERN-child-processes.**
  Met.
  `ssh -G` and the SSH start each log their spawn and their end and are waited on.
  The detached `lym gate farm start` is named through `selfexec.LymBinary`, logged at Info with its pid and reaped by `proc.Reap`.
  It registers itself as `RoleFarmStarter` under `HubOwner`.
- **Test isolation.**
  Met.
  The one test that starts the start script goes through `lymbin.StartFarm`.
  Every pair under test reaches ssh through the `-F` wrapper with no agent, on a loopback port with nothing listening.
  The rigs date the start stamp a day ahead, so no gate call under test starts a background SSH start.

## Observations not raised

The incremental rule keeps these from being raised in this round.
The parent may file them as board notes.

- After a `wsl --shutdown`, which the probe refusals in `internal/farmserve/probe.go` and the last paragraph of `docs/gate-farm.md` both ask for, the keeper window ends and the port proxy goes stale.
  The farm machine then stops answering over SSH until the next logon or a re-run of the setup script.
  Neither text tells the operator to re-run the setup script.
  MEDIUM if raised.
- The setup script registers its own path as the logon task, but `docs/gate-farm.md` says "run it once" and does not say to keep the file where it ran.
  If the file is deleted, every later logon fails without a message.
- `lym gate farm start` gives no way forward for a missing token file (`read the farm token: ...`), for `locate lymfarm: ...`, or when `ssh` is missing from `PATH`.
  In that last case, the resolve refusal says to fix the destination.
- The farm-side `start-<hub>.log` is appended on every start and never capped, unlike the hub-side `start.log`.
- The `## Tests` section of `_lym/landing/summary.md` still names `TestParseSSHConfig`, and says `TestRenderFarmSetupScript` checks the key, the port and the task name.
  The F18 fix removed that test and those assertions.
