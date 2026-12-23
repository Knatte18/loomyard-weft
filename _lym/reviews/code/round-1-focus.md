---
round: 1
focus:
  - "tools/deploy/signeddeploy.go lymForGate and runReleaseGate: check in the code the two claims the new order rests on. First, that a release gate run by the installed lym tests the lym built from the new commit across every test the release key selects, not the installed one. Second, that this call neither drains or replaces the hub's farm listener nor reconciles the hub's config."
  - "Where the release gate call runs now that no deploy lock is held during it: trace the farm-host and missing-release paths (installed lym with no signed release, no lym installed, peers lacking only that release) and settle whether other calls behave as the decision record asks, and whether docs/gate-farm.md, internal/gatecli/farmdoc.go and the comments in the code describe that behaviour correctly."
  - "tools/deploy/signeddeploy.go checkUnmoved and the error paths of run and installAndSign: for each way a deploy can stop before or after the install, settle whether the message states truly what was changed on the machine and names a way forward as the decision record asks, including a tree that changed during the gate."
  - "The way forward in the release gate failure message that tells the operator to remove the installed lym: settle whether following it is safe and works on a machine whose hooks, listeners and sessions run that binary, and whether the decision record's scope covers it."
  - "Install of the step-2 binary (copyExecutable through installBinary, the lymtemp build directory and its removal): settle whether the installed binary is the one built and tested, with the same stamp, linkage and mode as before, and whether the temporary directory is outside the Go bin directory and cleaned up without removing anything else."
  - "The deleted tools/deploy/releasesource_test.go and the removed moved-HEAD rows of TestSignRelease: settle whether every behaviour they asserted is still asserted by tools/deploy/signeddeploy_test.go, and whether that test would fail if the order, the deploy lock hold or the listener start were wrong."
  - "The no-release-key and --dev paths after the split of run in tools/deploy/main.go: settle whether their steps, order and output are unchanged."
  - "Texts describing the deploy order anywhere in the repository, inside and outside the diff's files (package docs, docs/, pattern/, scripts such as update-plugins.sh, comments in farm code), and the change description's mention of special handling such as awaitsOnlyTheRelease: settle whether any is now stale or missing."
---

Seed for round 1.
The entries follow the decision record's order requirements and "Take care" points, read against the diff's new flow in `tools/deploy`.
