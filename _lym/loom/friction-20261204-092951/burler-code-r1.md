# Burler fix, code round 1: farm NuGet lower bounds

The .NET farm fixture test (`TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks`, tier1) could not confirm F2's unverified NuGet fact:
the rig's farm failed to provision with "could not install libicu-dev: apt-get update exited 100: E: Could not open lock file /var/lib/apt/lists/lock - open (13: Permission denied)",
and the first subtest then ran into its 5 minute command timeout.
The whole run took over five minutes and showed nothing about the change.
