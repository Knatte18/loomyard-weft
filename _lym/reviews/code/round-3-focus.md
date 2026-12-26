---
round: 3
focus:
  - "The ruling to keep gaming mode's slot limit while the listed program runs, also after a thread count was picked, with the pick overriding gaming mode's CPUs only: does `policyOf` in `lymnet/peerengine/policy.go` set the gaming slot limit whether or not `Overridden` is set, while `gamingHolds` and `cpusInForce` still decide the CPUs alone, and what does the row `--threads 0` with `game.exe` running in `internal/peercli/cli_test.go` expect for the pool?"
  - "Do the texts on an overridden gaming mode agree with that ruling: `docs/gate-farm.md` near line 209, `lymnet/farmserve/doc.go` near line 314, the comments of `GamingState.Overridden`, `gamingHolds`, `SetGaming` and `ReportGaming` in `lymnet/peerengine/gaming.go`, `lymnet/peerengine/doc.go` near line 30, `gamingLine` and its comment in `lymnet/farmserve/watchshare.go` with the wanted lines in `lymnet/farmserve/watchshare_test.go`, `internal/peercli/doc.go` near line 59, and the gaming verb's help in `internal/peercli/cli.go` near line 354?"
---
