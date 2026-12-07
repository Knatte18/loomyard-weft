---
dispositions:
  - id: F1
    disposition: deferred
    reason: "TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks (internal/gatecli/farmdotnet_integration_linux_test.go) still fails now and then: a farm run of its subtest TheFarmGetsWhatItLacksOnceAndPassesBothTests crashes the CLR (Internal CLR error 0x80131506, exit 134), and the call runs the tier again on this machine. On 5b8e1e7da the first farm run crashed in 1 of 3 runs of the test alone and in 1 of 2 tier2 calls of the package. No change inside the test is known to end it: the review and round 1 place the cause in the farm server or the .NET runtime. The change description now says the crash can hit the first farm run as well as the second. Closing it needs the run's parent to decide: accept the test as it is until the investigation filed as board note farm-dotnet-clr-crash lands, or find and remove the cause in this run, which is work outside a fix round."
  - id: F5
    disposition: fixed
---

# Fixer report, round 2

## What I changed

- **F5** (commit `bc7c9dfb0`): measured `internal/gatecli` on `5b8e1e7da`, two calls per tier,
  with `lym gate test --wait --no-carry --host local --tier <n> ./internal/gatecli -- -count=1 -v`.
  tier1 took 37.2 and 34.6 s, and both calls passed.
  tier2 took 36.7 and 38.5 s;
  the 36.7 s call failed on the CLR crash of the .NET farm test's first farm run and holds the rerun on this machine.
  The study's preamble and its index entry give these figures.
  The change description's Times table and note give them too, and the sentence that the later commit changed docs alone is gone.
  Its per-test table now comes from the 38.5 s call on the same commit, with the sentences under it brought into line;
  the note on `TestGateTest_DetachedRun_FrontLifeCycle` failing is gone, since it passed in that call.
  `bc7c9dfb0` changes docs alone, so the measured tests are those of the branch tip.
- **F1** (change description only, still deferred): added to Design decisions that the crash can hit the first farm run as well as the second.
  The confirming call, `lym gate test --wait --no-carry --host local --tier 1 ./internal/gatecli -- -run TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks -count=3 -v`, failed 1 of 3 runs on the first farm run.

`lym loom validate-description` reports ok.
No test or code changed, so there was nothing to red-check.

## Self-check

No fork returned a finding: fix-code-correctness, fix-consistency, fix-proposal and fix-affected-set.

## Disputed

None.

## Deferred

- **F1**: see the entry in the frontmatter.

## Rulings

None.
