---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The swap back runs only when no farm server connects after the start, not whenever the kept serial is not reported. The proposed check installs an older kept release over a farm that serves a newer one from another machine, after an install the login refused before it stopped that server. The unusable mark is set only on the old entry's `command \"release-install\" is none of` line, as proposed."
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "A failed start is retried within the check bound, but the wait for the report gets the bound anew after a start succeeds. One shared bound leaves a late successful start a few seconds to connect, and the good release then goes into failed.json."
  - id: F8
    disposition: fixed-differently
    reason: "The pending record for the kept release is written ahead of the swap back, marked installing, rather than after the listener is seen to have ended. That also covers a killed listener, and a failed check of it records no failed release, which would overwrite the newer failed serial and let that release deploy again."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed-differently
    reason: "Besides closing the held connection on an early return, deployRelease now starts no deploy when the kept serial is at or above the release's. Closing alone would loop: each new Hello would start the deploy that returns early again."
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
---

## Changes

- F1: a farm user's server unpacks the stored release's plugin tar at its start, and never counts a mismatching release as running (`lymnet/farmserve`).
  The login's doc comment, `docs/gate-farm.md` and `PATTERN-lym-release` say where the plugin is checked.
  `TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn` gained a release 50 with another plugin tar.
  Red-checked: with the start-time check removed, the test failed at `update_integration_linux_test.go:505`, "the call never returned".
- F2, F3, F7, F8, F9, F10, F11, F13: `lymnet/farmlisten/deploy.go`, with a lost farm's reported serial cleared in `accept.go`.
  The pending record is written before the install and marked `installing`.
  `lymnet/farmlisten/deploy.go` joined the ticker allow list of `cmd/lym/daemonwakeups_test.go` for the lock poll; the commit carries its `Loosened-Check` line.
- F5, F6: the forced-command clause and the package docs name the farm user's login.
- F12: the cause names the serial that failed.
- F14, F15: the test's `Start` watches its context, and the login's refusal subtests run in parallel.
- Outside the findings: `TestAPeersLoginIsHeldToItsForcedCommandAndPorts` failed on this machine with `/usr/local/lib/lymfarm/login: not found`.
  The branch had made the login the forced command and the sshd container installed none; the container now installs it.
  The farm run skips this test.

No test covers the recovery from a failed install, the resume of an unconfirmed install, the start retry or the failed serial held in memory.

## Self-check

- fix-code-correctness, MEDIUM, a failed install can downgrade a serving farm: fixed.
- fix-code-correctness, LOW, the resumed unconfirmed install leaves the farm marked down: fixed.
- fix-code-correctness, LOW, no next connection after a failed install that left the server up: fixed-differently.
  The cause names `lym gate farm replace-listener`; a forced reconnect would repeat a persistent refusal in a loop.
- fix-code-correctness, LOW, the `kept >= serial` guard pushes over the link: disputed, every fix worse.
- fix-code-correctness, LOW, an unpack failure counts as a wrong plugin: disputed, every fix worse.
- fix-code-correctness, LOW, the plugin check is skipped for a release not yet running: fixed.
- fix-code-correctness, LOW, misnamed test variable: fixed.
- fix-code-consistency, MEDIUM, `farmserve` package doc on which release runs: fixed.
- fix-code-consistency, MEDIUM, `Options.Deploys` comment: fixed.
- fix-code-consistency, LOW, comments naming the old forced command: fixed.
- fix-code-consistency, LOW, `DeployPendingName` comment: fixed.
- fix-code-consistency, LOW, comments on when a status line is posted: fixed.
- fix-proposal, BLOCKING, the recovery check condemns a healthy farm: fixed-differently.
  It passes when any farm server is connected, not only one reporting a release at least as new as the kept one.
- fix-proposal, MEDIUM, the unconfirmed swap back leaves no deploy to follow: fixed.
- fix-proposal, LOW, one bound covers start and report: fixed.

## Disputed

- fix-code-correctness, the `kept >= serial` guard; ground: every fix worse.
  Deploying a release that is itself the kept one leaves nothing older to swap back to, so a failed check reinstalls the release that just failed (`lymnet/farmlisten/deploy.go:333`, `lymnet/farmlisten/deploy.go:532`).
  Dropping the guard without that redeploy loops through the early return at `lymnet/farmlisten/deploy.go:381`.
- fix-code-correctness, unpack failure; ground: every fix worse.
  The tar is unchecked input and can itself make the unpack fail, so passing on an unpack error would let unverified content count as running and be offered to callers (`lymnet/farmserve/release.go:131`, `lymnet/farmserve/push.go:62`).

## Deferred

None.

## Rulings

None.

## Gate

Every test of the changed packages passed.
The last change set's run reported one budget finding: `internal/gatecli` took 83.3s, and 68.2s on the re-run, against the 60s default.
Its slowest test was `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks`.
This round changed one comment in that package, and no baseline was raised.
The first run of the main fix group reported a CPU budget finding on `cmd/lym`, which did not recur when the package ran alone.
