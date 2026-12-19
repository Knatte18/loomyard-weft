# Card 14 — farm-cited-tests

**Edit:**
- `lymnet/farmserve_test#TestAPeersLoginIsHeldToItsForcedCommandAndPorts`
- `lymnet/farmserve#TestOwnUserServerConfinesAPeersRun`
- `lymnet/farmserve#TestAFarmUserServerTakesOnlyAVerifiedNewerSharedRelease`
- `lymnet/farmserve#TestOwnUserModeRefusesAMachineThatLacksItsNeeds`

**Uses:**
- `lymnet/farmserve#ownUserNeeds`
- `lymnet/farmserve#ownUserRefusal`
- `lymnet/farmserve_test#TestProbeMachine`
- `lymnet/farmserve#TestRunnerNamespacesAndMounts`

**After:**
- `7-farm-rig`

**Intent:**
Trim each `lymnet/farmserve` test a `pattern/` background cites to one case per clause its citations name, through the real mode (D4).

- `TestAPeersLoginIsHeldToItsForcedCommandAndPorts` keeps, through the real sshd, the forced command, the `permitlisten` ports and the refusal of an unnamed key (`pattern/PATTERN-gate-farm.md`), and the refusal of the approved key as another account, the farm-user-alone clause `pattern/PATTERN-peer-join.md` credits to it; its other step, a shell command refused under the forced command, merges into the forced-command case.
- `TestOwnUserServerConfinesAPeersRun` keeps the status-directory mask, the subordinate id, the tmpfs over home and `PATH` alone (`pattern/PATTERN-gate-farm.md`).
- `TestAFarmUserServerTakesOnlyAVerifiedNewerSharedRelease` keeps a case per check `pattern/PATTERN-lym-release.md` names: the pin (`AReleaseOfAnotherKeyIsNotTaken`), a newer serial (`ANewerReleaseIsProbedAndPutInPlace` and `AReleaseNotAboveTheStoredOneIsNotTaken`), no refusal (`ARefusedBuildIsNotTakenAgain`) and the plugin's tree hash (`ALymThatDoesNotMatchItsManifestIsNotTaken`); `AReleaseOfTheLymTheServerRunsIsStoredWithNoRestart` goes.
- `TestOwnUserModeRefusesAMachineThatLacksItsNeeds` keeps one case through the real mode: a machine that cannot start a runner is refused with `farmwire.ProbeMachineExit`, naming the cause.
  Its other rows go; no D2 table takes them, since `ownUserNeeds` and `ownUserRefusal` are already pure (D4).
- Each test keeps its name, file and tier; the one-word clause each background cites stays true, so no background changes.
- The checks `pattern/PATTERN-gate-farm.md` credits without a test name are kept where they are: the root refusal row of `TestProbeMachine` (`tier0`), and the install-directory mask and no-capability start of `TestRunnerNamespacesAndMounts` (D5); this card changes neither test.

**ImpactSummary:** Test-only: four cited `tier1` tests of `lymnet/farmserve` lose their uncited cases, names and files unchanged; no background, production file or other module changes.
