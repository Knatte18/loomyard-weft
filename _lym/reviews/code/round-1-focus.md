---
round: 1
focus:
  - "Root cause, cmd/lym/csharpfixtures_integration_test.go and the commit's Root-Cause trailer: what evidence shows that the dotnet build node count and GC heap count are what put the test binary over 4096 MB on the farm? The scan appears to find a single fixture directory, so one project is built. Settle whether -maxcpucount:1 changes the number of processes such a build starts at all."
  - "Effect of DOTNET_gcServer=0: which processes of this `build --disable-build-servers` run would otherwise use server GC (dotnet CLI, MSBuild, the compiler's own runtimeconfig), and does the variable override their setting?"
  - "What else scales with the host inside the counted process tree while the compile runs, such as other parallel tests in the cmd/lym binary or other .NET settings the compile leaves at their defaults? Settle whether the two settings cover what the decision record asks for: find why the limit is exceeded, then bound the compile's memory."
  - "Claims against evidence: the new comments on runDotnet and the build call, the commit message and _lym/landing/summary.md state that the compile holds about the same memory on every host, stays under the limit and that heaps do not grow with the processor count. Check each against what was measured or is documented, including the summary's own statement that no memory figures were taken and its statement that a single node loses no parallelism the build used."
---

The diff is one commit touching one test file.
The decision record's added ruling settles that there is no red-first test, so that point is not in the focus.
The ruling does fix the two settings, so the questions above are about whether the stated cause and the written claims hold.
