# Gate names each tier run's host and never carries a missing-tool skip

A tier placed on a farm host whose PATH lacked `dotnet` passed with its .NET-building tests skipped ("dotnet is not on PATH").
The call exited 0 and its output named no host; the next call then carried that pass as green.
A failed farm run's findings named no host either, so a fixer reproducing on the caller's machine could not tell the failure came from elsewhere.
Three of the repository's own farm tests also failed whenever the suite itself ran inside a farm run.

## What changes

- **Summary line names the host.**
  `gateslot.TierSummaryLine` adds `host local`, or `host farm:<machine>` for a record that names a farm machine, after the scope form:
  `gate test: tier1 diff host farm:septim wait 0.0s discovered 2 passed 1 failed 0 skipped 1 ...`.
  A carried tier ran nowhere and names no host.
  The line's readers (`FailedTier`, `TierDiscovered`) match `tier(\d+) .* discovered`, so they read it unchanged.
- **Failure report names the farm host and how to repeat the run there.**
  A failed farm run's entry reads `tier1 (exit 1) on the farm machine septim; repeat it there with --host farm, log <path>:`.
  The report's parsers cut the run label at ` (` and the outcome at `)`, so the added text leaves them unchanged.
  A local run's entry is as before.
- **Missing-program skips are detected.**
  The `go-json` counter records each test whose skip followed a line matching `not on PATH` or `no <program> [binary|program] on PATH`, the forms the repository's own tests print.
  The `vstest` counter reports none, since its console summary carries no skip reason.
- **On the farm such a skip reruns the tier here.**
  `farmRerunCause` treats it like an attempt with no verdict: the farm record is kept and the tier runs once more on local slots, as its one rerun.
  The rerun line names the count and the first test with its reason.
- **Such a pass is never carried.**
  A run that ends with a missing-program skip prints a line after its summary naming the first test and its reason.
  The line's way forward is `--host local` on the farm, or putting the program on PATH here.
  `runGreenAware` does not record that pass in the green record, so a later call runs the tier again instead of carrying it.
- **Farm runs mark their commands, and three farm tests skip inside one.**
  The farm runner sets `LYM_FARM_RUN=1` (`farmwire.RunEnv`) in every command's environment.
  `farmkit.SkipInsideFarmRun` skips a test there with the reason the test gives.
  `TestRunnerNamespacesAndMounts`, the `TheProcessCap` row of `TestRunnerMode` and `TestFarmRunGetsTheModulesItLacks/AModuleTheCallerCannotGetRunsTheTierHere` now use it.
  These start a farm of their own, and the enclosing farm run's namespaces, process cap and module setup stand between them and what they check.

## Design decisions

- A missing-program skip on the farm reruns the whole tier locally, not just the skipped tests.
  This uses the existing one-rerun path after a farm attempt and needs no new narrowing logic.
  The cost is a full local run whenever the farm lacks a program a tier's tests need.
- Matching farm placement to the programs a test needs was not built.
  The rerun covers the same finding without the gate first learning each test's tool needs.
- The three farm tests skip inside a farm run rather than being made to pass there.
  Each tests the farm sandbox itself from the outside, which a nested run cannot do.
  Their skip reasons do not match the missing-program pattern, so they neither trigger a rerun nor block the green record.
- Local runs keep their failure-report header as it was.
  The summary line already says `host local`, and leaving the header alone keeps every existing report reader and expectation as it was.

## Tests

- `TestTierSummaryLine`: rows expect `host local`, and a new row expects `host farm:septim`.
- `TestRenderFailureReport`: a farm run's header names the machine and `--host farm`.
  `TestTierFailedRun_NamesTheModuleOfItsRunDirectory` checks the host carries from the record.
- `TestCounters`: a test skipped with `dotnet is not on PATH` is a tool skip, and one skipped for another reason is not.
- `TestFarmRerunCause`: a farm result with a tool skip is rerun, with the cause text pinned.
- `TestSummaryLineShowsTheSlotWaitAlone`'s expected summary-line prefixes now carry `host local`.

## Merge danger

**Door:** two-way
**Blast radius:** gate
