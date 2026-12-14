---
round: 2
focus:
  - "The goal is to find why the cmd/lym tier1 test binary passes 4096 MB on the farm, then raise the limit or bound the memory. Check the cause the change now states (commit cf9a7794 and any later commit's Root-Cause trailer) against the farm kill lines in _bolt/.lym/gate/runs/20261214T074050Z-tier1-4126245.log, 20261214T074914Z-tier1-100817.log and 20261214T113545Z-tier1-2645478.log, which list memory for lym.test, a Go link process, dotnet and csc. Settle whether what the diff bounds or raises accounts for the excess, and what the run's parent has ruled on the means (-maxcpucount:1 with DOTNET_gcServer=0)."
  - "cmd/lym/csharpfixtures_integration_test.go, the comment at the -maxcpucount:1 argument (near line 76) and runDotnet's doc comment (near lines 138-139): settle whether each stated effect on MSBuild node count, garbage collector mode and the test binary's memory limit is supported by the kill lines or by a measurement."
  - "_lym/landing/summary.md, the Cause and Change sections: settle whether each claim about memory growing with the host, or staying the same on every host, carries figures and agrees with the kill lines, the code comments and the commit trailers."
---

The entries follow the open questions on the cause of the farm memory kill and on the three places that state it.
