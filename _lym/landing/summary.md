# docs/research: study the dotnet CLR crash in the .NET fixture tests

Adds `docs/research/dotnet-clr-crash-cause.md` and its index entry in `docs/research/README.md`.
The study asks why `dotnet` aborts with `Internal CLR error. (0x80131506)` in the .NET fixture tests.
It changes no code and fixes nothing.

What the report finds:

- The logs hold 27 crashes from 2026-12-06 to 2026-12-08: 25 in test farm runs and 2 in local runs on Neve.
- The crash did not reproduce: 0 crashes in 15 runs.
- The three crash reports all show the SDK's background workload update check running.
  They do not show which code faulted.
- The strongest candidate is a .NET 10.0.15 runtime fault set off by that check.
  A farm run has a fresh `HOME` and no network, so the check runs on every command and its lookups fail.
  This is not proven.
  The two local crashes left no crash report, so whether the candidate explains them is unknown.

The proposed change, not made here, is to set `DOTNET_CLI_WORKLOAD_UPDATE_NOTIFY_DISABLE=1` for farm .NET runs
in `dotnetSDKToolchain.settings` (`internal/farmserve/dotnet.go`), and in the local fixture tests' environments.

The direct `dotnet build` runs used `unshare -rn` on a one-project class library, not the farm itself.
Only the first of the three runs without the setting left evidence that the check had run.

## To check by hand

None of these was verified beyond what the report states.

- The report's table of changes around 2026-12-06 ("What changed around 2026-12-06"):
  check that no commit changing the farm's run environment is missing.
- The before figure in "The change it would take", 23 crashes against 160 runs:
  check that both numbers count the same test over the same runs.
  Crashes that show as passes since `00c04d2fe` are part of the question.
- "The candidate cause": the access time of the update-check sentinel on Neve does not show
  what the SDK measures its interval from.
  Check that nothing in the section, including its opening statement of when the check runs, rests on a guess.
- This description may repeat a claim the report does not support:
  check its crash counts against "Occurrences" and its run counts against "Reproduction".

## Merge danger

**Door:** two-way
**Blast radius:** docs
