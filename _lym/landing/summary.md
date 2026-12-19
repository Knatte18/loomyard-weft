# Count the git commands of six heavy test packages, and which can batch

Adds `docs/research/git-call-census.md`, a census of every git process the tier1 tests of six packages start:
`internal/loomcli`, `internal/battencli`, `internal/boardengine`, `internal/fabricengine`, `internal/fabriccli` and `internal/gatecli`.
It tallies the 38,451 processes by subcommand, argv shape and calling function,
splits fixture setup from the code under test, and ranks thirteen changes to the git layer and its callers by calls saved,
about 6,600 in all.
Each proposal notes how it changes production behaviour, since every call it removes also runs in production verbs.
The research index lists the report.

The census comes from the cost kit's census flags (`-costkit.git-census`), which write git's own trace2 events per process.
The study planned a `GIT_TRACE` file instead, and the report says so.
trace2 carries no Go stack, so each argv shape was matched to its call site in the source.

It also changes `clihelp.Execute` and `clihelp.ExecuteIn`:
a nil argument list now runs the command with no arguments.
cobra reads a nil list as the process's own `os.Args`, which in a test binary hold the test flags,
so any flag passed to the test binary, such as the census flags, failed every in-process run that passed nil.
Production callers already pass explicit lists, so only tests see the change.

## Design decisions

- The six packages ran once each at tier1 with `-parallel 1`, so the fixture marker splits fixture from code exactly.
  Each census matched its run's own cost line.
- The run times are not compared, since `-parallel 1` and the census slow the runs.
- Three subtests of `internal/loomcli`'s `TestValidatePlanCmd_NamesItsStagesOnStderrPastTheQuietPeriod` still fail under the census flags.
  They reach cobra by a path other than `clihelp`, so their git is missing from the census.
  The report names the gap; the test itself is unchanged.

## Merge danger

**Door:** two-way
**Blast radius:** clihelp
