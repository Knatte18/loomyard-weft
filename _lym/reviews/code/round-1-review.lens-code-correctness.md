```yaml
lens: code-correctness
outcome: reported
```

## Cases run

- `parseSSHConfig` — `ssh -G` output with user/hostname/port/two identityfiles → correct.
- `resolveSSHTarget` — user root → ok; user `knatte` → refusal correct; IPv6 host → way forward wrong (finding 8).
- `sshPublicKey` — no `.pub`, malformed `.pub`, `.pub` with passphrase-protected key not in agent → selection correct; the last leads to a later BatchMode failure (finding 3).
- `farmSetupScript` — elevation relaunch (drops `auto`, ok as manual run pauses); step 1 with absent file → correct; step 1 with an existing empty `.wslconfig` → wrong (finding 6); step 2 with sections present → correct; step 2 existing `systemd=false` → appends a second `[boot]` (edge, not filed); step 2 restart marker on `/run` → correct; step 3 on current Ubuntu with socket-activated ssh → wrong (finding 1); any failed step → still reports ready (finding 4); step 4 keeper detection first run / re-run → correct; step 5 after a port change → wrong (finding 7); step 7 logon run with `auto` → correct.
- `renderFarmStartProgram` — install fails → `set -e` → ssh exit 1 → "the start on … failed" (correct); started script fails at once → ssh exits 0, failure only in log (matches docs); script/log 0700/0600 under `umask 077` → correct.
- `startFarmOverSSH` — live+farm, evenIfConnected=false → correct; no token file → returns "read the farm token: …" with no way forward (LOW, not filed separately); ssh exit 255 for auth failure / changed host key → misclassified (finding 3).
- `runFarmStart` — lock held → correct; listen/ssh empty → refusal correct.
- `runFarmPair` — start error of any kind → turned into exit 0 with a promise (finding 2); refusal after `--ssh` write → leaves destination (finding 9); concurrent with a background start → unsynchronised (finding 5).
- `farmStartDue` — zero stamp, future stamp, Redialing, draining, not live → correct.
- `startFarmInBackground` — two concurrent gate calls → both spawn, second answers "another start runs" (correct); detach + reap → correct; log growth → unbounded (finding 10).
- `CheckFarmSSH` — empty, `-o…`, space → correct.
- `writeMachineKey` — correct.

## Findings

1. **BLOCKING · design · `internal/gatecli/farmssh.go:467` (setup script step 3)** — On current Ubuntu sshd does not end up on `{port}` on the first run. On Ubuntu 26.04 (checked on this machine) `ssh.socket` is `RequiredBy=ssh.service` and listens on `:22`; `sshd-socket-generator` rewrites the socket's port from `sshd_config` only at boot or `daemon-reload`. Step 3 writes the `Port {port}` drop-in after the WSL boot step 2 triggered, then runs only `systemctl enable --now ssh; systemctl restart ssh` — no `daemon-reload`, no `ssh.socket` restart — so the socket-activated sshd uses the inherited `:22` socket, nothing listens on `{port}`, yet step 5 prints "Ready". Works only after the next WSL restart/logon. Fix: `systemctl daemon-reload; systemctl restart ssh.socket ssh` (or disable `ssh.socket`). Evidence read: `systemctl cat ssh.socket ssh.service`, `/usr/lib/systemd/system-generators/sshd-socket-generator`.

2. **MEDIUM · design · `internal/gatecli/pair.go:235-238`** — pair turns every `startFarmOverSSH` error into success and promises "the hub's gate calls start it once the farm machine answers over SSH". That holds only for `errFarmUnreachable`; a failed install on the farm (ssh exit 1), keep-server errors, an unparsable listen port, a candidate-lookup failure or a `resolveSSHTarget` error are not cured by the farm answering, and the minute-by-minute background starts fail the same way out of sight in `start.log`. Fix: refuse on errors other than `errFarmUnreachable`. Evidence: farmssh.go:567-572, pair.go:235-238.

3. **MEDIUM · design · `internal/gatecli/farmssh.go:568` / `:648`** — Exit 255 is classed "the farm machine does not answer over SSH", but ssh exits 255 also for authentication failure (BatchMode with a passphrase-protected key not in the agent, a `.pub` whose key was never authorised) and for a changed host key (`StrictHostKeyChecking=accept-new` refuses a changed key, which a reinstalled distribution behind the same port has). The way forward "check that the farm machine is on and has run the setup script" is wrong for the host-key case (needs `ssh-keygen -R`), and background starts retry every minute.

4. **MEDIUM · design · `internal/gatecli/farmssh.go:454-482`** — No step's failure stops the setup script or reaches the operator: cmd continues after a failed step, so a failed `apt-get install`, `systemctl` failing (systemd not running), `wsl` failing or an empty `hostname -I` (then `netsh … connectaddress=` with no address) still ends with "Ready" from step 5 and the logon task registered. Inside step 3 `;` separators also hide a failed install. No `errorlevel` checks anywhere.

5. **MEDIUM · design · `internal/gatecli/pair.go:235` with `farmssh.go:633`** — pair calls `startFarmOverSSH` without holding `FarmStartLockName`, so it can overlap a background `lym gate farm start`. Both install programs truncate-write the same `start-<hub>.new` on the farm (pair.go `renderInstallProgram`: `> partial` then `mv`); concurrent writers on one inode can interleave, so a corrupted start script can be moved into place and started.

6. **LOW · design · `internal/gatecli/farmssh.go:460` (setup step 1)** — An existing but empty `.wslconfig`: `Get-Content -Raw` returns `$null`, `$t.TrimEnd()` throws on the first key, then `-replace` yields `""`, so `networkingMode=nat` is lost while `$added` still reports it as set. (Error message shown; next run adds the key and restarts WSL again.)

7. **LOW · design · `internal/gatecli/farmssh.go:474` (setup step 5)** — When the port changes, the delete names only the new `listenport`; the old port's port proxy (stale address) and its firewall rule `lymfarm SSH <old>` stay, leaving the old port open inbound.

8. **LOW · design · `internal/gatecli/farmssh.go:406`** — The way-forward `ssh://%s@%s:%s` is an invalid URI for an IPv6 host name (needs `[…]`).

9. **LOW · design · `internal/gatecli/pair.go:171-187`** — `--ssh` is written to the machine layer before `resolveSSHTarget` and `sshPublicKey`; a pair refused for a non-root user or a missing key leaves that destination in place, and every gate call's background start then fails on it once a minute.

10. **LOW · design · `internal/gatecli/farmssh.go:695-700`** — `.lym/farm/start.log` is opened append and never trimmed; with the farm machine off a refusal is appended about once a minute, unbounded.

Tool calls:
- `systemctl cat ssh.socket ssh.service` + generator listing + `/etc/os-release` — context held no data on how current Ubuntu activates sshd, which finding 1 rests on.

No throwaway repositories created.
