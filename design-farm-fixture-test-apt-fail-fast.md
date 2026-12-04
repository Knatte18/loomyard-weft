# Gate test tier1 farm fixture test burns its 5 minute timeout when farm provisioning fails on apt permission

`farm-fixture-test-apt-fail-fast` · Note · bug, farm, gate, dotnet

Imported from [issue #391](https://github.com/Knatte18/loomyard/issues/391).

What happened: a burler code round ran the tier1 test `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks`. The rig's farm failed to provision with "could not install libicu-dev: apt-get update exited 100: E: Could not open lock file /var/lib/apt/lists/lock - open (13: Permission denied)". The first subtest then ran into its 5 minute command timeout, and the whole run took over five minutes.

Why it is abnormal: the provisioning error is known at the start, yet the test neither fails fast nor skips with that reason. The agent got a timeout instead of the cause and learned nothing about its change. A test that needs root apt access in an unprivileged session should detect that up front.

What to do: make the farm fixture test fail or skip immediately when provisioning fails, naming the apt permission error. Decide whether this test belongs in a tier that runs without apt rights.

Provenance: task farm-nuget-test-restore; note burler-code-r1.md.