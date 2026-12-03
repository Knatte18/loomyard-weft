---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Restarts ssh.socket only when `systemctl is-enabled` says so, and stops ssh first, instead of testing `systemctl cat ssh.socket`: that test also passes for an installed but disabled socket, which the restart would then start, and systemd refuses to start a socket while its service runs (from systemd knowledge, not run). Read on this host: ssh.socket has RequiredBy=ssh.service and sshd-socket-generator is installed. Not verified inside a WSL distribution."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "Tests `%errorlevel% neq 0` instead of `if errorlevel 1`, which is false for a negative exit code such as the -1 wsl.exe can return (not run on Windows). Also covers steps 6 and 7, adds `set -e` to step 2 and `$ErrorActionPreference='Stop'` to the PowerShell steps, and prints Ready or Setup failed once at the end."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "Calls the blocking `lock.AcquireWriteLock`, which exists in internal/lock, directly; a try-acquire before it changes nothing."
  - id: F9
    disposition: fixed-differently
    reason: "The extracted `newFarmPairing` takes the listen address instead of the port, so the test covers the port parse too."
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed-differently
    reason: "Adds O_TRUNC beside O_APPEND instead of replacing it, so a start that still writes the log leaves no hole in it."
  - id: F21
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- `internal/gatecli/farmssh.go`: the setup script (F1, F5, F10, F11, F17), ssh refusals by cause (F4), teardown logs (F7), `newFarmPairing` (F9), the IPv6 way forward (F12), the start log cap (F20) and `proc.Reap` (F21).
- `internal/gatecli/pair.go`: pair refuses on a start failure other than an unreachable machine, naming the setup script (F3); it takes the start lock (F8), writes the destination only after it resolves (F13), and the start script no longer waits for a key (F16).
- `internal/gatecli/doc.go`, `docs/gate-farm.md`: follow the changes above.
- `internal/gatecli/farm_test.go`: adds `TestNewFarmPairing` (F9); removes `TestParseSSHConfig`, the static fragments of `TestRenderFarmSetupScript` (F18) and one `TestSSHPublicKey` row (F19), each with a `Loosened-Check` trailer.
- `internal/gatecli/pair_integration_linux_test.go`: the SSH start subtest runs through `lymbin.StartFarm` (F2); pair tests run ssh through a wrapper with an empty config and no agent (F6).
- `internal/farmserve/scheduler.go`, `serve.go`: the no-RAM-root way forward (F14).
- `internal/farmserve/pairings.go`: the skipped-pairing warning (F15).
- `cmd/lymfarm/main.go`: `holdWindow` removed (self-check).

### Gate findings

- The round's comments in `internal/gatecli/doc.go` held two wrapped breaks and one over-long line.
  They are now one sentence per line, and the commit changes comments only.

### Verification

- Tiers 0 and 1 of `internal/gatecli` and `internal/farmserve` passed after the fixes: 1235 passed, 0 failed, 3 skipped.
- Tiers 0 and 1 of `internal/gatecli` and `cmd/lymfarm` passed after the self-check corrections: 1040 passed, 0 failed, 1 skipped. `cmd/lymfarm` has no test files, and `go vet ./cmd/lymfarm` passed.
- Tier 0 of `internal/gatecli` passed after the comment repair: 690 passed, 0 failed, 50 skipped.
- The setup script was not run on Windows or WSL; its batch, shell and PowerShell lines are checked by reading only.
- The failing `internal/configreg` test that the review's Rejected section names was not run or changed here.

### Red checks

- `TestNewFarmPairing`: with the pairing's token prefixed by the digest, it failed on `Token:feed0a0b`, want `0a0b`.
- `TestStartScript/TheSSHStartProgramStartsTheScriptInItsOwnSessionWithItsOutputInALog`: with `setsid -f bash` replaced by `:`, it failed on an empty start log.
- F6 changes the environment of the pair tests and no assertion.

## Self-check

- fix-code-correctness, LOW, `Permission denied` also matches a denied connect: fixed; the match is ssh's `Permission denied (`.
- fix-code-correctness, LOW, some start failures name no way forward in pair's refusal: fixed.
- fix-consistency: no findings.
- fix-proposal, LOW, running the setup script again does not cure a passphrase key with no agent: fixed; the way forward names the agent.
- fix-proposal, LOW, with `PasswordAuthentication no` gone, the docs do not say the opened port reaches other users' password login: fixed in `docs/gate-farm.md`.
- fix-affected-set, LOW, `holdWindow` in `cmd/lymfarm/main.go` still waits for a key for a window no start opens: fixed by removing it.
- fix-affected-set left F3, F4, F7, F18 and F19 without a search of their own.

## Disputed

None.

## Deferred

None.

## Rulings

None.
