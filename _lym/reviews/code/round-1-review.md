---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/pair_integration_linux_test.go:298
    summary: no test fails if the start script fetches and installs the hub's build while a running farm server holds lymfarm.lock, the guard that keeps a running server's installed binary from being replaced
    fix: "In TestStartScript/AnInstalledServerOfAnotherBuildTakesTheHubsBuildUnlessTheFarmRefusedIt, after the second start has connected (farmkit.WaitState on connected) and before stop, put another build at rig.installed() by writing it to a new file in rig.pairing.InstallDir and os.Rename onto rig.installed() (writing the running binary in place fails with text file busy). Use a script that passes its probe, such as \"#!/bin/sh\\necho <farmwire.HandshakeVersion>\\n\", so the installed-server loop execs it and it hands off. Run rig.start(t) again, wait for that script to exit, then assert that rig.installed() still holds those bytes and that no lymfarm.previous of the hub's build replaced the kept older one. Unverified: that the hand-off exec of the probe-passing stub ends the script without disturbing the running server; if it does not, use rig.built at another path for the stub instead."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/pair.go#startScriptRun
    summary: the fetch-first fallback's messages misname the cause; with no installed server a fetched build failing on the machine prints that an installed one starts instead and ends with exit 1, not machine_exit, and a fetched build that passed but could not be installed is blamed on a failed probe
    fix: "In startScriptRun's fetch-first block, call probe \"$partial\" and keep its status. On status 2 with neither $server nor $previous executable, stop with the machine-failure message naming $partial and exit \"$machine_exit\", as probe_or_stop does. Print \"so an installed one starts instead\" only when $server or $previous is executable. When probe passed but `unlocked install_fetched` failed, set a flag (e.g. uninstalled=1) and make the final stop name that the fetched build of SHA-256 $sha256 could not be put in place while the installed one fails its probe, instead of the \"neither ... passes its start probe\" line."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/pair.go:700
    summary: the header comment renderStartScript writes into the start script still says it fetches the server only when no installed one passes its probe
    fix: "In renderStartScript's values, change the header line to say the script starts the farm server of hub <hub>, first fetching the hub's build when the installed one is another build the farm did not refuse, and otherwise fetching it when no installed one passes its probe."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/lymdirs/dirs.go:334
    summary: FarmServerLockName says only the running farm server holds the lock and FarmPreviousServerName says it keeps the server an update replaced, but the start script now takes the lock to install and moves the installed server to the previous name
    fix: "In internal/lymdirs/dirs.go, extend FarmServerLockName's comment to say a start script takes it briefly to replace the installed server while no server runs; change FarmPreviousServerName's comment to say it keeps the farm server an update or a start's install replaced."
  - id: F5
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/pair_integration_linux_test.go:511
    summary: TestFarmPair's root-destination check now runs under isolatedSSH, a change neither Goal point asks for and no traced change forces, and the change description does not mention it
    fix: "If internal/gatecli's tier passes without it, revert the TestFarmPair hunk (restore lymbin.Run without isolatedSSH). If the gate needs it to pass on this machine, keep it and add one line to _lym/landing/summary.md's ## Tests section naming the change and the host ssh config it shuts out. Unverified: whether the gate fails without it."
---

The diff does both things the Goal asks for.
It sends the caller's farm build first when the installed one differs and the farm has not refused it, and it prunes the hub's kept builds down to the current one and those connected farms run.
I found no BLOCKING defect.
The script's branches fall through to the installed or previous server, and `$partial` is cleaned up on every path.
fd 9 is closed before any `exec`.
The `probe`/`probe_or_stop` split keeps the old stop-on-machine-failure for the installed, previous and later-fetched servers.
The prune's warning-only failure and `.keep-*` exemption match the docs.
The `Root-Cause:` and `Loosened-Check:` trailers hold.
The docs, help text and package doc describe the new order.

### [MEDIUM] The no-server-running guard on the fetch-first install has no test

**Location:** `internal/gatecli/pair_integration_linux_test.go:298`

**Issue:** `unlocked` keeps the start script from replacing the installed binary a running server starts its runners from.
Every `TestStartScript` subtest starts with no server running, so dropping the `unlocked true` guard or `unlocked install_fetched` fails no test.
A break would put another build under a live server, which lands wrong code on the farm.

### [LOW] The fetch-first fallback's messages misname the cause

**Location:** `internal/gatecli/pair.go#startScriptRun`

**Issue:** On a fresh farm with no installed server, a fetched build whose probe fails on the machine prints "so an installed one starts instead".
The script then ends with exit 1 and "neither ... nor an installed one passes its start probe".
Before the change this case stopped with `machine_exit` and the machine-failure message.
A fetched build that passed its probe but could not be installed, because a server took the lock or an `mv` failed, is also blamed on a failed probe.

### [LOW] The rendered start script's header comment is stale

**Location:** `internal/gatecli/pair.go:700`

**Issue:** The header still says the script fetches from the hub only when no installed server passes its probe.

### [LOW] The lymdirs doc comments for the lock and previous-server files are stale

**Location:** `internal/lymdirs/dirs.go:334`

**Issue:** The start script now takes `lymfarm.lock` and moves the installed server to `lymfarm.previous`.
Both comments still name only the running server and the update path.

### [LOW] The TestFarmPair ssh-isolation change is outside the Goal

**Location:** `internal/gatecli/pair_integration_linux_test.go:511`

**Issue:** Commit f692619c6 changes how the root-destination refusal test resolves ssh.
Nothing in the Goal or the rest of the diff calls for it, and the change description does not mention it.

## Rejected

- code-correctness finding 3: the lock is released before `exec`, so a second hub's start could replace the installed server before the exec'd server takes `lymfarm.lock`. Rejected: that start installs only after its own fetch, which takes seconds, while `serveHeld` takes the lock before its probe. Holding fd 9 across `exec` would make the server's own flock on a new open file conflict with itself.
- code-correctness finding 4: the prune removes a build a farm is still fetching from an earlier start of another build. Rejected: the Goal says to keep exactly the current build and those a connected farm runs, and the code does that. A farm that misses a fetch is sent the build again at the next start.
