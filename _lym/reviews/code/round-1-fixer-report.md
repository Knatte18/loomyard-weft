---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The held farm remembers every machine it has refused, not only the last, since two refused machines redialling in turn would otherwise warn at every redial. The refused-farm subtest is not extended, since the logger's output is process-global and the subtests run in parallel."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed-differently
    reason: "The test kills the listener with SIGKILL instead of ending it with rig.endListener. An ended listener cancels its runs on the farm itself, so the test still passed with the server's own cleanup removed."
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
    disposition: fixed
  - id: F21
    disposition: fixed
  - id: F22
    disposition: fixed
  - id: F23
    disposition: fixed
  - id: F24
    disposition: fixed
  - id: F25
    disposition: fixed
  - id: F26
    disposition: fixed
  - id: F27
    disposition: fixed
  - id: F28
    disposition: fixed
  - id: F29
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- F1: a call whose words hold an `-overlay` flag stays local.
- F2: `farmserve.RunnerMode` is the one declaration of the mode word.
- F3, F23, F24: config keys in full form, the `listen` help and the gate-slot background.
- F4: one Warn per refused machine while a farm is held, Debug after that.
- F6: a request over the frame cap falls back to this machine, and the environment travels once, on `RunRequest.Env`. The protocol version is not bumped, since version 2 is new in this branch.
- F7: `lym gate status` shows a farm of another protocol version as down.
- F8: the `Loosened-Check:` trailer is on an empty commit.
- F15, F16: a farm lost during the upload refuses the lease, and an empty run end keeps the buffered output.
- F17: the run phase carries the farm's name, and a capped call names it instead of local holders.
- F18, F22: `Started` is called once on a fallback, and a farm rerun records its local slot wait.
- F19: the stamped modified flag comes from `git status` through the new `gitrepo` method `HasUncommittedChanges`. No existing method did this: `WorktreeChangedFiles` reads through go-git.
- F20, F21: `info/exclude` lines are written last, and a file behind a symlinked directory is left out of the tar.
- F25: `gaterun.CrashSignals` and `gaterun.TierExitCode` replace both copies.
- F9 to F14 and F26 to F29: the tests the findings ask for.

Facts the review left unverified, as read in the code:

- F10: both guards act on processes whose executable path ends in `.test`, so the rows run a copy of the shell under such a name.
- F13: an error from `Run` after the tree was sent falls back; the row pins a refusal at that point.
- F14: the rig's tree can be made clean by committing the fixture, and the second farm call is carried.
- F17: the phase is written as JSON to `phase.json`, so the farm's name is a new field of it.

Outside the review, because the gate failed on it before any fix of this round could be committed:
`gateslot.WithTestCacheOff` was reached by no main package since the branch's last commit before this round.
It is removed, and its test rows run through `TierEnv` with the same expected values.

Gate repair after this report was first written:
comments this round added that wrapped mid-sentence are rewritten as one sentence per line, in `gatecli` and `gitrepo`.
No code changed.
The gate over the changed packages, `--tier 0 --tier 1`, then passed: 2272 passed, 0 failed, 1 skipped.

## Red checks

Each was run through `lym gate test --tier 1` with the covered code broken, and failed; the code was then restored.

- `TestFarmRoute`: overlay rows and the temp-checkout row, with each condition removed.
- `TestRunFarmFallsBackAndRerunsLocally`: starts, lease request, phases, holders at the listing, rerun wait, summary line, second shortage and second pressure stop.
- `TestRunFarmAttempt`: the process cap, memory cap, cancelled call, late refusal and oversized request rows.
- `TestFarmRunRequest`: with no environment sent.
- `TestFarmStatusReadsALiveListenerByItsLock/AnotherProtocol`: with the protocol case removed.
- `TestFarmStatusShowsHostsAndDownReason`: with the recorded wait host ignored.
- `TestFarmRunSeesTheWorktree`: the stray line listed the excluded files with the patterns dropped; the mode and link assertions failed with each dropped.
- `TestFarmRunPassIsCarried`: with no pass recorded for a farm run.
- `TestFarmRunOfALostListenerIsEndedAndRemoved`: with the server's cancel on a lost connection removed.
- `TestFarmListenerReplacementWaitsForItsActiveRun`: with the active-run wait skipped.
- `TestSocket`: failing tree (the client's close removed), lost during upload, lost before the run request, drain file event.
- `TestRunSession`: unwritable spool, escaped process, oversized result.
- `TestRunnerMode`: memory guard and watchdog rows with the settings dropped, the watchdog line with its print removed, and the sent-only variable with the environment dropped.
- `TestRunAttempt`: caller cancel and guard stop.
- `TestWorktreeTarAndExcludePatterns`: the replaced directory, and `HasUncommittedChanges` reading through go-git.
- `TestExitCodeOf`, `TestDecodePairing/FieldNames`, `TestLeaseEnv`: moved or changed assertions.

## Self-check

- fix-code-correctness, LOW, the watchdog row asserts no watchdog line: fixed.
- fix-consistency, LOW, `gitrepo` doc gives no reason for the CLI read: fixed.
- fix-consistency, LOW, `treestream_integration_test.go` header: fixed.
- fix-consistency, LOW, a farm rerun's summary line omits the local wait: fixed.
- fix-affected-set, MEDIUM, a farm lost after the grant and before the run request is a no-verdict attempt: fixed.
- fix-affected-set, LOW, the C# red-first form can go to the farm: fixed.
- fix-proposal, MEDIUM, the watchdog row passes on an unrelated failure: fixed (same as the first line).
- fix-proposal, MEDIUM, the watchdog row depends on CPU share: fixed. One busy sample now fills the window; the row still needs real CPU time.
- fix-proposal, MEDIUM, a failing guard row leaves its binary running: fixed.
- fix-proposal, LOW, two alternating refused machines warn at every redial: fixed.

## Open observation: an intermittent test failure, not fixed

`TestFarmRunMatchesLocal/PrebuiltCarriesTheCallersIdentity` failed in two of the full gate runs and passed in the others.
Its call ran locally with "no farm is connected to the farm listener".

The likely cause is inferred from the code and not confirmed.
`configengine.Set` writes `gate.yaml` with `os.WriteFile`, and the loader fills missing keys from the template.
A listener that reads the file mid-write would then see the farm off, drain, and be replaced by one the farm has not yet redialled.
No finding covers this, and the change would lie in `configengine` or the listener's drain, so it is left for the parent.

## Disputed

None.

## Deferred

None.

## Rulings

None.
