```yaml
lens: code-tests
outcome: reported
```

**Critical behaviours and the tests that pin them**

- Setup script never holds the farm token → `TestFarmPair` asserts `!strings.Contains(script, token)` (pair_integration_linux_test.go diff line 384). Pinned.
- A destination ssh would read as an option (`-oProxyCommand=…`) is refused → `gateslot` config rows "a machine farm.ssh that ssh would read as an option is refused" / space row (CheckFarmSSH); pair's `--ssh` path calls the same function. Pinned.
- A public key with shell/batch metacharacters never reaches the batch script → `TestSSHPublicKey` row `AMalformedPublicKeyIsPassed`. Pinned.
- Setup script has CRLF endings and no placeholder left → `TestRenderFarmSetupScript`. Pinned.
- Farm starter is spared by a subject's process end → `internal/runproc/end_test.go:490` new `RoleFarmStarter` record. Pinned.
- A gate call starts no SSH start while a farm is connected/draining/redialing or within the retry minute → `TestFarmStartDue`. Pinned.
- Test rigs never trigger a background SSH start → `sshPairing` dates the start stamp a day ahead; `listen`-only rigs set no `gate.farm.ssh`, so `startFarmInBackground` returns early. Covered.
- Start program runs the script detached with its output in the farm log → new `TestStartScript` subtest. Pinned.
- The pairing `startFarmOverSSH` sends carries the hub's token, the kept server's digest and candidates on the listen port, on stdin only (never in ssh argv) → **none**.

**Findings**

1. MEDIUM — class `design` — `internal/gatecli/pair_integration_linux_test.go` `TestFarmPair` (diff lines 355–390). The diff removes the assertions that pair's output carried the token, the digest, the listen port and the start-script path, and `TestRenderPairCommand`'s check that no secret appears outside the stdin-fed program; nothing replaces them. The pairing is now built inside `startFarmOverSSH` (farmssh.go diff lines 552–561), and no test checks its token/digest/candidates or that ssh's argv holds none of them — every test reaches ssh as unreachable, so the program never runs. A leaked token gives its holder root commands on the farm; a wrong token or port means the farm never connects. No `Loosened-Check:` trailer on any commit in range. Fix: split the pairing/argv build into a pure function and assert token, digest, candidate port and a secret-free argv at tier0.

2. MEDIUM — class `design` — `internal/gatecli/pair_integration_linux_test.go` `sshHome` (diff lines 285–306), `sshPairing`, and `TestFarmPair`'s pair runs. The tests run real `ssh -G` / `ssh`, which read the running user's `~/.ssh/config` and `known_hosts` through the password database, ignoring the `HOME` the test sets. An operator config with an absolute-path `IdentityFile` is skipped by `sshHome` (`CutPrefix "~/"`), so `sshPublicKey` reads the operator's real `.pub` and the literal-key assertion fails (or pair refuses); a `ProxyCommand`/`ProxyJump`/`Match exec` for `Host *` makes the test reach out past loopback. The outcome depends on machine state outside the test. Fix: give the ssh call a config seam (e.g. `-F` with a test-written file) so the test controls what ssh reads.

3. LOW — class `design` — `internal/gatecli/farm_test.go` `TestParseSSHConfig` (diff lines 115–138) and `TestRenderFarmSetupScript` (diff lines 196–232) are narrow tests that `TestFarmPair` already covers: it runs real `ssh -G` → `parseSSHConfig` → `sshPublicKey` → `renderFarmSetupScript` and asserts the script holds `publicKey+" lymfarm"` and `'Port <port>\n'` (diff line 384), which fails if user/port/identity-file parsing breaks. `TestRenderFarmSetupScript`'s key/port assertions duplicate that, and its `Register-ScheduledTask` / `listenport=…` fragments pin the script's static text. Fix: drop `TestParseSSHConfig`; keep only the CRLF and leftover-placeholder checks of `TestRenderFarmSetupScript` (or fold them into `TestFarmPair`'s read of the setup script).

4. NIT — class `design` — `internal/gatecli/farm_test.go` `TestSSHPublicKey` rows (diff lines 151–152): `AnIdentityWithNoPublicKeyIsPassed` is redundant with `TheFirstIdentityWithAPublicKeyWins`, where `id_rsa` already has no `.pub`, so passing over an identity without one is exercised there. Drop the second row.

Tool calls:
- One Bash call reading `internal/farmserve/provision.go` apt flags, a real `ssh -G` output, and the template's farm tier lines — to learn how `ssh -G` prints identity files and whether the farm installs openssh-client (it does not, but the setup script's openssh-server brings it, so no finding).
- No throwaway repository created.
