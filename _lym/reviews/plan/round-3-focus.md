---
round: 3
focus:
  - "Card 2 (`_lym/plan/02-listener-reports-and-pushes.md`), farm of another build that is sent nothing: follow a gate call's lease through `hub.newRelay` (`internal/farmlisten/relay.go`), `hub.provision` (`internal/farmlisten/provision.go`), `listenerLeaser.Farm` (`internal/gatecli/farmroute.go`) and `requestLease` (`internal/farmserve/connection.go`). Does the call end up running on its own machine, as D5 asks, both for a dev-build hub that signs releases and for a farm of a build before this change, and does a planned test check it?"
  - "Cards 4 and 5, D4's offer of the running release to every connected listener that lacks it: after the migration store makes a release running with no restart, which held listeners are offered it, what happens to a second holder of the same release whose push arrives once that serial runs, and what does a failed store do? Read `takeReleasePush`, `takeReleaseHeld`, `refuseRuns` and `dialer.serveRuns` in `internal/farmserve`."
  - "Card 2, `releasekit.RecordPlugin`: does what it puts in Claude Code's installed-plugins record meet `PATTERN-test-stand-ins` and its background file under `pattern/`, including what that entry asks of the recording's source and of a contract test, and can the card's writer produce it without a research step?"
  - "Card 8, the declared `PATTERN-lym-release` text (another machine's lym installs only as a verified, newer release, probed before it runs): list every path in the cards that installs another machine's lym, among them the start script on a farm holding no release (`startScriptRun` in `internal/gatecli/pair.go`), card 6's return to that path after a dropped release, and the old update frames on a farm of an earlier build. Is each one either within the entry or named as an exception in the background file card 8 writes?"
  - "Card 6, the start script's refuse step: can a swap cut before its store lead it to record and drop a healthy release as refused? Does the step check that the installed file is that release's lym?"
  - "Card 6, `lym farm refuse-release`: does the card's Intent state what the new verb can let through and what bounds it?"
  - "Card 5's broad test, step 6: can the second key's listener, which already holds R3, push it at its next connection and race the check that the first receiver is offered nothing after the repin?"
---

The first four entries cover the areas the next fix round changes.
The last three are places in cards 5 and 6 that are still open questions for a fresh look.
