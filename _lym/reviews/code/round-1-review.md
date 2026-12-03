---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmssh.go:167
    summary: "Setup step 3 writes the Port drop-in but never reloads systemd or restarts ssh.socket, so on a current socket-activated Ubuntu sshd stays on port 22 after the first run while step 5 still prints Ready."
    fix: "In farmSetupScript step 3 (farmssh.go:167), replace the tail 'systemctl enable --now ssh; systemctl restart ssh' with 'systemctl daemon-reload; if systemctl cat ssh.socket >/dev/null 2>&1; then systemctl restart ssh.socket; fi; systemctl enable --now ssh; systemctl restart ssh', so the sshd socket generator re-reads the Port line before the socket restarts and a distribution without ssh.socket keeps working. Unverified: the socket-activation behaviour was read from systemd units on the reviewing host (Ubuntu 26.04), not inside a WSL distribution."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/gatecli/pair_integration_linux_test.go:316
    summary: "The subtest TheSSHStartProgramStartsTheScriptInItsOwnSessionWithItsOutputInALog starts the farm's start script through a raw exec.Command(\"bash\"), which PATTERN-test-isolation forbids: a test starts a farm server or its start script only through lymbin.StartFarm."
    fix: "In that subtest, replace the exec.Command(\"bash\") run with lymbin.StartFarm(t, []string{\"bash\"}, []byte(renderFarmStartProgram(pairing)), stderr), as the other TestStartScript subtests do at pair_integration_linux_test.go:126, then wait for that command before polling the log. Keep the log poll and its assertion unchanged. Unverified: whether StartFarm's cleanup reaches the script that setsid -f detaches; the script ends by itself once no candidate answers, which the assertion already waits for."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/pair.go:235
    summary: "runFarmPair turns every startFarmOverSSH error into exit 0 with the promise that gate calls start the farm once it answers, though only errFarmUnreachable is cured that way; a failed install, keep-server error, listen-port parse, candidate lookup or resolveSSHTarget error repeats every minute out of sight in start.log."
    fix: "At pair.go:235-238, keep the not-started message only when errors.Is(err, errFarmUnreachable). For any other non-nil err return refuse(\"%v\", err), after the setup script is written (it already is at that point), so pair exits non-zero naming the cause."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmssh.go:268
    summary: "Every ssh exit 255 is reported as the farm machine not answering, but ssh exits 255 also on a refused key and on a changed host key, which accept-new refuses after a distribution is reinstalled; the way forward then names the setup script instead of the real fix, and background starts retry each minute."
    fix: "In startFarmOverSSH at farmssh.go:268, before wrapping errFarmUnreachable, check ssh's stderr: when it holds 'Host key verification failed', return an error whose way forward is to remove the old key with ssh-keygen -R naming the destination's host and port, then re-run; when it holds 'Permission denied', return an error whose way forward is to re-run the setup script that lym gate farm pair writes, so it authorizes this machine's key. Neither error wraps errFarmUnreachable, so with F3's fix pair refuses on them. Keep errFarmUnreachable for every other exit 255."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmssh.go:159
    summary: "No step of the setup script checks its result: a failed apt-get install, a systemctl that fails because systemd does not run, a failed wsl call or an empty hostname -I still end in 'Ready' from step 5 and a registered logon task, so the operator never learns a step failed."
    fix: "In farmSetupScript, chain step 3's commands with && instead of ; and end it with a check that sshd listens on the port, such as 'ss -ltn | grep -q :{port}'. After each wsl and powershell step add 'if errorlevel 1 set failed=1' (with 'set failed=' at the top), and have the step-5 PowerShell exit non-zero when $ip is empty. Before the final pause, print 'Setup failed; see the messages above' instead of letting Ready stand when failed is set. Keep the logon-task registration, so the next logon retries."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/pair_integration_linux_test.go:355
    summary: "sshHome and the pair runs drive the real ssh, which reads the running user's ~/.ssh/config through the password database whatever HOME the test sets: an absolute-path IdentityFile or a Host * ProxyCommand on the machine changes the outcome or reaches past loopback."
    fix: "In pair_integration_linux_test.go, add a helper that writes an empty ssh config file and an executable 'ssh' wrapper script in t.TempDir() that runs 'exec /usr/bin/env -u SSH_AUTH_SOCK ssh-real-path -F <that config> \"$@\"', with the real ssh path resolved once through exec.LookPath(sshProgram) before the wrapper dir joins PATH. In sshHome call the wrapper path instead of sshProgram, and in sshPairing and TestFarmPair add 'PATH=<wrapper dir>:'+os.Getenv(\"PATH\") to the env passed to lymbin.RunWithEnv. os/exec keeps the last of duplicate env keys, so the child's ssh resolves to the wrapper. Unverified: that no other code the pair runs reads ~/.ssh outside ssh."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/gatecli/farmssh.go:265
    summary: "resolveSSHTarget and startFarmOverSSH each wait on an ssh child but log only its spawn, while PATTERN-child-processes asks a path to log the teardown wherever it waits on a process."
    fix: "After cmd.Output() in resolveSSHTarget (farmssh.go:99) log at Debug 'gate farm: ssh -G ended' with the destination and err, and after cmd.Run() in startFarmOverSSH (farmssh.go:265) log at Info 'gate farm: the SSH start ended' with the destination, the exit code and err."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/pair.go:235
    summary: "pair calls startFarmOverSSH without the farm directory's start lock, so it can overlap a background lym gate farm start; both install programs write the same start-<hub>.new and the second mv then fails under set -e."
    fix: "In runFarmPair, take lock.TryAcquireWriteLock on filepath.Join(filepath.Dir(farmPaths(location).Lock), lymdirs.FarmStartLockName) around the startFarmOverSSH call; when the lock is held, wait for it with lock.AcquireWriteLock if that exists in internal/lock, otherwise report that another start runs in farmStart. Unverified: the blocking acquire's name in internal/lock."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gatecli/farmssh.go:252
    summary: "No test checks the pairing startFarmOverSSH sends, its token, digest and candidate port, now that TestFarmPair's assertions on the printed command are gone and every test reaches ssh as unreachable."
    fix: "Extract the pairing assembly at farmssh.go:252-255 into a function taking the hub name, token, digest, port and candidate seams, and add a tier0 row in farm_test.go asserting the token hex, the digest and that each candidate ends in the listen port, with literal expected values."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmssh.go:160
    summary: "Setup step 1 loses networkingMode=nat on an existing empty .wslconfig: Get-Content -Raw returns null, the first TrimEnd throws, and the key is reported as set though it is not written."
    fix: "In step 1, change \"$t=''; if (Test-Path $f) { $t=Get-Content $f -Raw }\" to \"$t=''; if (Test-Path $f) { $t=[string](Get-Content $f -Raw) }\", so an empty file reads as an empty string."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmssh.go:174
    summary: "After the port changes, a re-run deletes only the new port's proxy, so the old port's proxy and its firewall rule stay and keep the old port open inbound."
    fix: "In step 5, before adding the proxy, remove every firewall rule whose DisplayName starts with '{title} ' but is not '{title} {port}', and delete each portproxy v4tov4 entry on 0.0.0.0 whose connectport is not {port} and whose listenport matches a removed rule's port; or name the cleanup as a hand step in docs/gate-farm.md."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmssh.go:106
    summary: "The non-root refusal's way forward builds ssh://root@host:port by plain formatting, which yields an invalid URI for an IPv6 host."
    fix: "At farmssh.go:106-107, format the host and port with net.JoinHostPort(target.host, target.port), which brackets an IPv6 host, giving ssh://root@<joined>."
  - id: F13
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/pair.go:172
    summary: "pair writes --ssh to the machine layer before resolveSSHTarget and sshPublicKey run, so a pair refused for a non-root user or a missing key leaves that destination for every gate call's background start to fail on."
    fix: "In runFarmPair, run resolveSSHTarget and sshPublicKey on the --ssh value before writeMachineKey, and write gate.farm.ssh only once both succeed."
  - id: F14
    severity: LOW
    class: design
    origin: handler
    location: internal/farmserve/scheduler.go#noRootRefusal
    summary: "The no-RAM-root way forward, here and in prepareRAMRoot's warning in serve.go, names lym gate farm start, which starts nothing while that farm is connected, and a server serving without a RAM root is connected."
    fix: "In noRootRefusal (scheduler.go) and prepareRAMRoot's warning (serve.go#prepareRAMRoot), change the way forward to stop the farm's server as root on the farm machine, then run lym gate farm start on the hub's machine, which starts it as root."
  - id: F15
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmserve/pairings.go:67
    summary: "The skipped-pairing warning still says pasting a new lym gate farm pair command replaces it; no command is pasted any more."
    fix: "At pairings.go:67, change the text after the semicolon to: running lym gate farm pair on the hub's machine replaces it."
  - id: F16
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/pair.go:474
    summary: "startScriptRun's stop() comment and its 'Press a key to close this window.' prompt describe a console window, but every start now runs under setsid with output to a log and no terminal."
    fix: "At pair.go:474-477, drop the /dev/tty read line from stop() and change its comment to: stop prints its cause and exits with the code $2."
  - id: F17
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/farmssh.go:167
    summary: "Step 3's drop-in sets PasswordAuthentication no for every user of the distribution, beyond the board entry's sshd with Neve's key for root; docs/gate-farm.md:31 claims root login by key alone."
    fix: "In step 3's printf, drop the PasswordAuthentication no line, keeping PermitRootLogin prohibit-password, which already limits root to keys."
  - id: F18
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gatecli/farm_test.go:341
    summary: "TestParseSSHConfig and the key and port assertions of TestRenderFarmSetupScript repeat what TestFarmPair covers through the real ssh -G, parseSSHConfig, sshPublicKey and renderFarmSetupScript; TestRenderFarmSetupScript's Register-ScheduledTask and listenport fragments pin the script's static text."
    fix: "Delete TestParseSSHConfig, and in TestRenderFarmSetupScript keep only the CRLF check and the leftover-placeholder loop, dropping the want list."
  - id: F19
    severity: NIT
    class: design
    origin: lens:code-tests
    location: internal/gatecli/farm_test.go:364
    summary: "TestSSHPublicKey's row AnIdentityWithNoPublicKeyIsPassed repeats TheFirstIdentityWithAPublicKeyWins, where id_rsa already has no public key file."
    fix: "Delete the AnIdentityWithNoPublicKeyIsPassed row."
  - id: F20
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmssh.go:395
    summary: "The background start log .lym/farm/start.log is opened for append and never trimmed, gaining up to a refusal a minute while the farm machine is off and gate calls run."
    fix: "In startFarmInBackground, before opening the log, truncate it when os.Stat reports it past a named size constant such as farmStartLogCap = 1 << 20, by opening it with O_TRUNC instead of O_APPEND."
  - id: F21
    severity: NIT
    class: consistency
    origin: handler
    location: internal/gatecli/farmssh.go:411
    summary: "startFarmInBackground hand-rolls go cmd.Wait() where every other detached spawn in the repository uses proc.Reap."
    fix: "Replace the comment and the goroutine at farmssh.go:410-411 with proc.Reap(cmd); proc is already imported there."
---

### [BLOCKING] Setup script leaves sshd on port 22 on a socket-activated Ubuntu

**Location:** internal/gatecli/farmssh.go:167

**Issue:** Step 2 restarts WSL when it turns systemd on, so the boot runs `sshd-socket-generator` before step 3 writes `/etc/ssh/sshd_config.d/10-lymfarm.conf`.
Step 3 then runs only `systemctl enable --now ssh; systemctl restart ssh`.
On an Ubuntu whose `ssh.service` is socket-activated, the generator re-reads `Port` only at boot or `daemon-reload`, so `ssh.socket` keeps listening on 22.
sshd takes the inherited socket and never binds the destination's port.
Step 5 prints `Ready` anyway, and pair's start finds the farm unreachable until the next WSL restart or logon.
The code-correctness fork read the units and the generator on a 26.04 host.

### [BLOCKING] A new test starts the start script outside `lymbin.StartFarm`

**Location:** internal/gatecli/pair_integration_linux_test.go:316

**Issue:** PATTERN-test-isolation's Testkit section reads: "A test starts a farm server or its start script only through `lymbin.StartFarm`."
The new subtest pipes `renderFarmStartProgram` into a raw `exec.Command("bash")`, whose `setsid -f` starts the start script outside StartFarm's namespace and cleanup.
Every other `TestStartScript` subtest goes through `lymbin.StartFarm`.

### [MEDIUM] pair promises a later start for errors no later start cures

**Location:** internal/gatecli/pair.go:235

**Issue:** Any error from `startFarmOverSSH` becomes the line "the hub's gate calls start it once the farm machine answers over SSH", and pair exits 0.
That holds only for `errFarmUnreachable`.
A failed install on the farm (ssh exit 1), a token or keep-server error, or a resolve error fails the same way in every background start, logged only in `.lym/farm/start.log`.

### [MEDIUM] ssh exit 255 always reads as an unreachable machine

**Location:** internal/gatecli/farmssh.go:268

**Issue:** `sshUnreachableExit` covers every exit 255.
ssh exits 255 also on `Permission denied` under BatchMode and on `Host key verification failed` after a reinstall behind the same port, which `accept-new` refuses.
`lym gate farm start` then names the setup script as the way forward (farmssh.go:348).
pair calls it "not started yet", and the background start retries each minute with no chance of success.

### [MEDIUM] The setup script reports Ready whatever failed

**Location:** internal/gatecli/farmssh.go:159

**Issue:** cmd runs every line regardless of the previous one's errorlevel.
Step 3 joins its commands with `;`, so a failed `apt-get install` or `systemctl` is hidden.
Step 5 prints `Ready` even with an empty `$ip`, after which `netsh` writes a proxy with no connect address.
The logon task registers in every case, so the operator learns of a failure only when the hub finds the farm unreachable.

### [MEDIUM] Integration tests read the operator's own ssh config

**Location:** internal/gatecli/pair_integration_linux_test.go:355

**Issue:** OpenSSH takes `~` and the user config from the password database, not `HOME`.
`sshHome` writes keys only for identity files under `~/`.
`TestFarmPair` and the farm rigs then run pair, whose `ssh -G` and `ssh` apply the operator's `Host *` settings: an absolute `IdentityFile` makes the key assertion fail, and a `ProxyCommand` runs a real command.

### [MEDIUM] ssh waits log no teardown

**Location:** internal/gatecli/farmssh.go:265

**Issue:** PATTERN-child-processes asks every path that starts a process to log its spawn, and its teardown wherever it waits for one.
`resolveSSHTarget` and `startFarmOverSSH` wait on ssh and log only the spawn.

### [LOW] pair's SSH start takes no start lock

**Location:** internal/gatecli/pair.go:235

**Issue:** `runFarmStart` holds `start.lock`, and pair does not.
A pair that overlaps a background start runs two install programs into one `start-<hub>.new`.
Both carry the same pairing, so the content matches, but the second `mv` fails under `set -e` and that run reports a failed start.
The code-correctness fork filed this MEDIUM; it is lowered because both writers write identical bytes.

### [LOW] The pairing sent over SSH is untested

**Location:** internal/gatecli/farmssh.go:252

**Issue:** The diff dropped `TestFarmPair`'s checks that the printed command carried the token, digest and port, since that command is gone.
The pairing built in `startFarmOverSSH` has no replacement check, because every test reaches ssh as unreachable.
A wrong token or port leaves the farm unconnected and the gate on this machine; it corrupts no record, so this is LOW.

### [LOW] Empty .wslconfig loses networkingMode

**Location:** internal/gatecli/farmssh.go:160

**Issue:** `Get-Content -Raw` on an empty file returns `$null`, and `$t.TrimEnd()` throws on the first key.
The first key is then reported as set but never written.
NAT is WSL's default, so the effect stays small.

### [LOW] A port change leaves the old proxy and firewall rule

**Location:** internal/gatecli/farmssh.go:174

**Issue:** The delete names only the new `listenport`.
A re-run with another port keeps the old proxy, pointing at a stale address, and the old `lymfarm SSH <port>` rule allowing inbound.

### [LOW] IPv6 destination in the non-root way forward

**Location:** internal/gatecli/farmssh.go:106

**Issue:** `ssh://%s@%s:%s` gives `ssh://root@fe80::1:2222`, which no ssh reads as host and port.

### [LOW] A refused pair keeps the destination it was given

**Location:** internal/gatecli/pair.go:172

**Issue:** `writeMachineKey` runs before `resolveSSHTarget` and `sshPublicKey`.
A refused non-root destination stays written, and each gate call's background start refuses on it.

### [LOW] The no-RAM-root way forward names a verb that does nothing then

**Location:** internal/farmserve/scheduler.go#noRootRefusal

**Issue:** `noRootRefusal` and `prepareRAMRoot`'s warning answer a connected farm.
`lym gate farm start` answers "the farm on … is connected, so nothing was started" while a farm is connected (farmssh.go `startFarmOverSSH`).
The server has to be stopped first.

### [LOW] pairings.go still names a pasted command

**Location:** internal/farmserve/pairings.go:67

**Issue:** The diff reworded line 34 of the same file and missed this warning.

### [LOW] stop() still talks to a window

**Location:** internal/gatecli/pair.go:474

**Issue:** Every start now runs detached under `setsid` with its output in a log.
The comment and the `/dev/tty` prompt describe the shortcut's window, which is gone.

### [LOW] PasswordAuthentication off for every user

**Location:** internal/gatecli/farmssh.go:167

**Issue:** The board entry asks for sshd with Neve's key for root.
The drop-in also turns password login off for every user in the distribution.
That is more than `docs/gate-farm.md` states and more than the entry asks for.

### [LOW] Narrow tier0 tests that TestFarmPair covers

**Location:** internal/gatecli/farm_test.go:341

**Issue:** `TestFarmPair` asserts the written script's key line and Port line, which fails on any break in `parseSSHConfig`, `sshPublicKey` or the port fill.
`TestParseSSHConfig` and `TestRenderFarmSetupScript`'s key and port checks repeat that, and the scheduled-task and portproxy fragments pin static script text.

### [NIT] Redundant TestSSHPublicKey row

**Location:** internal/gatecli/farm_test.go:364

**Issue:** The first row already passes over `id_rsa`, which has no public key file.

### [NIT] start.log grows without bound

**Location:** internal/gatecli/farmssh.go:395

**Issue:** Appends happen at most once a minute and only during gate calls, but nothing ever trims the file.

### [NIT] Hand-rolled reap

**Location:** internal/gatecli/farmssh.go:411

**Issue:** `proc.Reap` is the repository's one helper for this wait.

## Rejected

- code-affected-set F1 (`internal/configreg/configreg_test.go:292` still pins gate's machine keys without `farm.ssh`, and `TestModules_EveryTemplateKeyClassified` fails): a failing test is the verify gate's to report, per the rubric's Do-not-flag list. The gate run with scope `all` will fail on it.
- code-scope F1 (`memory` and `guiApplications` left to the operator): the board entry's script list names neither, and both are tuning values the farm's probe does not require, so the one-script goal does not cover them.
