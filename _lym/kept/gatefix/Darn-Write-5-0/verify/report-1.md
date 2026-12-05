The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/farm-dotnet-shm-skip/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/farmserve.TestRunSession/RefusedTree_APathThatLeavesTheTree:
internal/farmserve/runsession_integration_linux_test.go:309: the run directory's home = [d .dotnet/], <nil>; want it empty

github.com/Knatte18/loomyard/internal/farmserve.TestRunSession/ShortFreeSpaceDuringTheRunIsFlagged:
internal/farmserve/runsession_integration_linux_test.go:482: the run directory's home = [d .dotnet/], <nil>; want it empty

github.com/Knatte18/loomyard/internal/farmserve.TestRunSession/ACancelEndsTheRunner:
internal/farmserve/runsession_integration_linux_test.go:513: the run directory's home = [d .dotnet/], <nil>; want it empty

github.com/Knatte18/loomyard/internal/farmserve.TestRunSession/AProcessThatLeftTheRunnersGroupEndsWithTheRun:
internal/farmserve/runsession_integration_linux_test.go:458: the run directory's home = [d .dotnet/], <nil>; want it empty

github.com/Knatte18/loomyard/internal/farmserve.TestRunSession/ARunnerThatEndsWithNoResultLeavesNoProcess:
internal/farmserve/runsession_integration_linux_test.go:458: the run directory's home = [d .dotnet/], <nil>; want it empty

github.com/Knatte18/loomyard/internal/farmserve.TestRunSession/APassingCommandGivesItsResult:
internal/farmserve/runsession_integration_linux_test.go:482: the run directory's home = [d .dotnet/], <nil>; want it empty

github.com/Knatte18/loomyard/internal/farmserve.TestRunSession/ACancelEndsTheWaitForTheTree:
internal/farmserve/runsession_integration_linux_test.go:412: the run directory's home = [d .dotnet/], <nil>; want it empty

github.com/Knatte18/loomyard/internal/farmserve.TestRunSession/ASpoolThatCannotBeWrittenEndsTheRun:
internal/farmserve/runsession_integration_linux_test.go:385: the run directory's home = [d .dotnet/], <nil>; want it empty

github.com/Knatte18/loomyard/internal/farmserve.TestRunSession/RefusedTree_AGitComponent:
internal/farmserve/runsession_integration_linux_test.go:309: the run directory's home = [d .dotnet/], <nil>; want it empty

github.com/Knatte18/loomyard/internal/farmserve.TestRunSession/RefusedTree_AHardLink:
internal/farmserve/runsession_integration_linux_test.go:309: the run directory's home = [d .dotnet/], <nil>; want it empty

github.com/Knatte18/loomyard/internal/farmserve.TestRunSession/RefusedTree_AFileBelowASymlink:
internal/farmserve/runsession_integration_linux_test.go:309: the run directory's home = [d .dotnet/], <nil>; want it empty

github.com/Knatte18/loomyard/internal/farmserve.TestRunSession/RefusedTree_AFileOverASymlink:
internal/farmserve/runsession_integration_linux_test.go:309: the run directory's home = [d .dotnet/], <nil>; want it empty

github.com/Knatte18/loomyard/internal/farmserve.TestRunSession/AnExtraStreamAloneIsReadAheadOfTheTree:
internal/farmserve/runsession_integration_linux_test.go:365: the run directory's home = [d .dotnet/], <nil>; want it empty

github.com/Knatte18/loomyard/internal/farmserve.TestRunSession/EachDependencyStreamIsKeptInItsLanguagesCache:
internal/farmserve/runsession_integration_linux_test.go:365: the run directory's home = [d .dotnet/], <nil>; want it empty

github.com/Knatte18/loomyard/internal/farmserve.TestRunSession/TheRunnersTimeoutIsInItsResult:
internal/farmserve/runsession_integration_linux_test.go:425: the run directory's home = [d .dotnet/], <nil>; want it empty

github.com/Knatte18/loomyard/internal/farmserve.TestRunSession/AnOverdueRunnerThatIgnoresItsEndIsKilled:
internal/farmserve/runsession_integration_linux_test.go:458: the run directory's home = [d .dotnet/], <nil>; want it empty

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
