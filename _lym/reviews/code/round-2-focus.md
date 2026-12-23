---
round: 2
focus:
  - "In tools/deploy/signeddeploy.go (run, installAndSign, copyExecutable), follow a signing deploy and a new deploy on a machine whose Go bin directory does not exist yet. Does it reach a signed, installed lym, and does the fixture in tools/deploy/signeddeploy_test.go (newDeployFixture) let a test see that case?"
  - "In tools/deploy/signeddeploy.go, read each error from the build to the signing, the red-release-gate message in run included. Does each say truly what changed on the machine, and can its way forward be followed, and undone, both with and without an installed lym and when the next gate is red? Does _lym/landing/summary.md agree?"
  - "In tools/deploy/signeddeploy.go and tools/deploy/release.go, which refusals about the built lym can still happen only after the plugins or lym have been changed, although the facts they rest on are known before?"
  - "In tools/deploy/signeddeploy.go (runReleaseGate), when no lym is installed the gate runs from a temporary build directory. Which processes can that call start that outlive the directory? Check internal/gatecli/pair.go and internal/gatecli/run.go."
  - "In internal/adoptcli/deploy.go (deployStale), a deploy whose HEAD moved exits 0 with the old lym still installed. What does lym adopt report and do then, and do the tests in internal/adoptcli/adopt_test.go cover it?"
  - "The deploy lock is now taken only just before the install, after the release gate. Which texts, comments and tests still assume it is held for the whole deploy, or that the signed release is the installed lym's? Look at internal/gatecli/farmchoice.go, internal/gatecli/farmdoc.go, internal/netstate and docs/gate-farm.md."
  - "The release gate now runs before anything is installed, not only before the signing. Which texts still describe the old order? Look at pattern/, docs/, internal/gateslot and internal/farmlive/doc.go."
---

The entries follow the failure paths of the new deploy order and the texts that describe it.
