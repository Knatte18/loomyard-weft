---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "No shared constructor covers the runners without a notifier, and shuttleengine cannot import orchcli. So the root pre-run installs a process-wide link notifier that such a runner falls back to, instead of wiring SetNotifier at each construction. It carries the link notice alone, so no other notice changes on those runners."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "Deferring the repair for a kept strand would leave a strand later removed by `lym reed remove` never repaired. finalize still repairs a kept run, and `lym reed remove` now repairs too, beside the stop verb that already did."
  - id: F7
    disposition: fixed-differently
    reason: "An opened session ends by `lym reed remove` on itself, so the repair hangs on that verb and on the stop verb. A revival first puts back an ended tented session's links and then checks them, rather than only refusing."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
---

## Changes

- F1: `relaunchUnderAccount` and `relaunchForReprompt` repair the old session's links before the record is overwritten.
- F2: the link tests moved to `accountlinks_linux_test.go`, with the runtime skips gone.
- F3: `shuttleengine.InstallLinkNotifier`, installed by `orchcli.InstallLinkNotifier` from the root pre-run, for runners with no notifier.
  The change description now says who is mailed.
- F4: `finalize` defers the repair, so its early error returns run it too.
  `wait.go` and `run.go` keep their line counts.
- F5 and F8: the Claude engine names a link for every shared entry `~/.claude` holds, and a failed stat of one fails no launch.
  An account keeping its own file in such a place is refused a tented start, as its own `settings.json` already was.
- F6, F7: `lym reed remove` and the stop verb repair a removed strand's links, an opened session's included.
  The opened session's record carries its links and tenting.
  A revival repairs and then checks.
- F9: the failure line names a removal step only while something stands at the link, and names a step when `Remake` is empty.
- F10, F11, F12: doc comments and `doc.go`.

### Red checks

Each of these failed with its covered code broken, then passed once restored:

- `TestRunner_PutsBackSharedAccountLinksAfterATentedSession`: the fork-audit, relaunch, fresh-strand resume, stopped opened session,
  removed opened session (installed notifier and damaged run record) and missing shared entry cases.
- `TestRunner_ChecksSharedAccountLinksBeforeATentedStart`: both revival cases.
- `TestRunner_StartsSessionsInTenter`: the opened session's record reads tented.
- `TestPrepare_WritesArtifactsAndReturnsConsistentLaunch`: the account's own `settings.json` is named.
- `TestRemove_ForegroundRemoval`: the already-gone and cascade rows.
- `TestRootPreRun_InstallsTheHubNotifiers`: the link notifier's install.

No test drives the mail route in `orchcli/linknotifier.go`: not red-checked, since none was added.

## Self-check

- fix-code-correctness, MEDIUM, removal skips an opened session past a damaged run record: fixed.
- fix-code-correctness, MEDIUM, `main.go` comment claims every notice is signed TENTER: fixed.
- fix-code-correctness, LOW, revival check fails open on the same condition: fixed.
- fix-code-correctness, LOW, the fresh-strand resume repair has no test: fixed.
- fix-code-consistency, MEDIUM, an untented revival overwrites the tented mark unrepaired: fixed.
- fix-code-consistency, MEDIUM, three texts say a strand with no run record records nothing: fixed.
- fix-code-consistency, LOW, `doc.go` omits the revival's new refusal: fixed.
- fix-code-consistency, LOW, `orchcli/doc.go` and a test comment omit the new installer: fixed.
- fix-proposal, MEDIUM, a self-removing strand's notice is sent as an external sender: fixed, by posting as the program first.
- fix-proposal, LOW, a racing repair tells the operator to remove an intact link: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
