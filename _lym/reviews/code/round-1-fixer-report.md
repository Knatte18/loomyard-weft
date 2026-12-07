---
dispositions:
  - id: F1
    disposition: deferred
    reason: "The CLR crash of the package test's second farm run is not caused by this change's test flow, and no change inside the test ends it. With the earlier flow put back (the local run before the farm, and the second rig.restore at the top of the subtest) the test still crashed in 3 of 6 runs; the review's first candidate, rig.restore(t) back as the subtest's first statement, did not end the crash either, and the committed tree crashed in 1 of 3. The crash is the first dotnet call of the farm's second run (Fatal error, Internal CLR error 0x80131506, exit 134) with nothing on the farm server's stderr, so the cause lies in the farm or the .NET runtime, a separate investigation outside a fix round (the change description names the board note farm-dotnet-clr-crash). Closing it needs the run's parent to decide: accept the test as it is until that investigation lands, or schedule the investigation in this run."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Fixer report, round 1

## What I changed

- **F2** (commit `eb6d1f29c`): `TheFarmGetsWhatItLacksOnceAndPassesBothTests` now also wants `record.Command` equal to `dotnet test 'Library.Tests/Library.Tests.csproj'`,
  `record.RunDir` equal to the rig's prime joined with `dotnet`, and `record.Discovered == 2`.
  The two string values were read from the record a failing run printed, not from the code that renders them.
  The run directory is under a per-run temporary root, so it is derived from the rig's prime, which the test owns, not from the gate's code.
  Red-check, `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` through `lym gate test --tier 1`:
  with `record.Command` and `record.RunDir` set to `"broken"` in `internal/gatecli/tierrun.go`, both farm runs failed at the record check and printed `Command:broken RunDir:broken`;
  with `counts.discovered+1` in the same record, both runs failed at the record check and printed `Discovered:3`.
  Each break was restored, and `git diff` then showed no change to `tierrun.go`.
- **F3** (commit `aab582d56`): restored the row "a pytest tier that writes no JUnit file is no verdict" in `runAttemptRows`, as the base held it.
  No cheaper driver exists in `farmroute_integration_linux_test.go`, so I did not look for one.
  Red-check, `TestFarmFlowsOnOneLiveFarm` through `lym gate test --tier 1`:
  with `ResultsWhole: resultsWhole || true` in `runFarmAttempt`'s `farmcore.AttemptFacts`, the row failed with `noVerdict = ""` and every other row passed;
  restored, the test passed (41 of 41 in its call) and `git diff` showed only the row.
- **F4**: the change description at `_lym/landing/summary.md` now opens with a per-test table of the farm tests' wall time,
  split into the subtests' runs and the rest (setup and wait for units), with the command and the call it came from.
  The same change brings the "What changes" bullets into line with F2 and F3 (the JUnit row stays, the .NET test checks command, directory and discovered count),
  and adds one line to the design decisions on the crash.
  `lym loom validate-description` reports ok.
  The change description sits under `_lym`, so it is not committed.
- **Study note** (commit `5b8e1e7da`, from the self-check): the test-time study's cut note said every live row that only provoked one end was gone; it now names the JUnit row that stays.

I tried the review's first F1 candidate and the earlier flow in the working tree, then reverted both, since neither ended the crash; the committed tree holds neither.

## Disputed

None.

## Deferred

- **F1**: see the entry in the frontmatter.
  Reproduction: `lym gate test --wait --no-carry --host local --tier 1 ./internal/gatecli -- -run TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks -count=6 -v` crashed in 3 of 6 runs with the earlier flow in place, and in 1 of 3 on the committed tree.
  A tier2 call of the whole package on the final tree also failed `TestGateTest_DetachedRun_FrontLifeCycle` (a non-farm test this change does not touch), which the change description now notes.

## Rulings

None.

## Self-check

- fix-code-correctness, BLOCKING (carried): F1 is still open and must be reported deferred, not fixed. Disposition: fixed as proposed, F1 is reported deferred with the parent's decision named.
- fix-code-correctness, LOW: the `Discovered` term had no red-check of its own. Disposition: fixed as proposed, `counts.discovered+1` broke it and the check failed, restored.
- fix-consistency, LOW: the study's cut note still said every provoking live row was gone. Disposition: fixed as proposed, the note names the JUnit row.
- fix-proposal, LOW: `RunDir` is derived from the rig, not a literal. Disposition: fixed differently by design already made, the run directory sits under a per-run temporary root, so no fixed literal exists; the red-check showed the check catches a wrong directory.
- fix-proposal, LOW: the `Command` literal pins the gate's quoting. Disposition: no change, the strictness is intended.
- fix-proposal, LOW: F3's restored row costs about 0.03 s. Disposition: no change, no flaw.
- fix-proposal, LOW: the change description's setup column counts a single-run test's run as setup, and the two-thirds sentence holds for the .NET test only. Disposition: no change, the prose names the column "setup and wait" and the sentence names the .NET test.
- fix-proposal, MEDIUM: the review's F1 candidate was tried and did not end the crash. Disposition: no change, the same fact the F1 deferral records.
- fix-affected-set: no findings.
