---
round: 3
focus:
  - "In the commit history of d9c0253a0f76392a3d08777852d448bfb1adb851..HEAD, settle whether a new commit (not an amend) carries a Root-Cause trailer that meets ruling arbiter-r1-4d1253. That ruling keeps -maxcpucount:1 and DOTNET_gcServer=0 in cmd/lym/csharpfixtures_integration_test.go, accepts that the farm tree may stay over gate.memory_quit_mb's 4096 MB, and asks for a trailer naming the cmd/lym test binary lym.test's own memory plus the Go link process as the cause, with no memory bound claimed. Commit cf9a7794 carries a trailer blaming the host's processor count, and commits 1e0661ed and 53948e18 carry no trailer."
  - "Check every figure and claim in any commit message added after 53948e18 against the memory guard's kill lines in _bolt/.lym/gate/runs/20261214T074050Z-tier1-4126245.log, 20261214T074914Z-tier1-100817.log and 20261214T113545Z-tier1-2645478.log, where lym.test held 3032-3055 MB, a Go link process 646-659 MB, dotnet 176 MB and csc 95-113 MB. Does each message agree with them, and with the change description in _lym/landing/summary.md?"
---
