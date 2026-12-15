---
round: 2
focus:
  - "internal/farmserve/release.go (promotePrevious and its aside directory) and internal/farmserve removeUpdateLeftovers: does any directory name the farm composes in its install directory come from lymdirs, as PATTERN-lym-files requires, and does the next start sweep what a cut or failed promotion leaves?"
  - "internal/farmserve/release.go (releaseStore.store), internal/farmserve/push.go (connection.receivePlugin, pushRefusal) and internal/farmserve/update.go (updater.swap): can a release of lower serial replace a stored release of higher serial, through overlapping pushes or a pending update of another lym?"
  - "internal/farmserve/push.go (takeReleasePush) and updater.begin/blocked: when a second listener pushes the release the farm is already taking, is it told the right thing and asked again if the first push or swap fails?"
  - "internal/farmserve/connection.go (takeRepin, serveRuns) and releaseStore.repin: after a repin, are the other open connections judged by the new pin, in both directions?"
  - "internal/farmlisten/repin.go (repinHeld) and hub.repin in internal/farmlisten/update.go: when a --repin names the key the farm already pins, does the Paths.Repin mark go away, or can it later repin the farm without an operator?"
  - "internal/gatecli/pair.go startScriptRun release branch: is the stored release recorded as refused only when the installed server is that release's lym and its probe failed, and is the previous binary checked against the previous record before it is used?"
  - "internal/farmserve/update.go swap and keepStoredAsPrevious: does a failed rename or store leave the earlier release fallback (record and binary) as it was, as the doc states?"
  - "The tests the diff adds or changes for the sites above (TestFarmReleaseRecords, TestACallerOfAnotherBuildIsGrantedNoRun, TestStartScript, the farmlisten release test, and the broad update_integration_linux_test.go test): does each new row fail without the change it covers?"
---

Round 1 was judged CONTINUE. The focus entries name where to look; each is stated in full and does not depend on an earlier round.
