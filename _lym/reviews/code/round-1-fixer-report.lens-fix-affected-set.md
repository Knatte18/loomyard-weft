No findings. Each set was covered.

- **F1:** `configreg_test.go:291` is the only test or code outside `gateslot` that lists the gate machine keys.
- **F3:** `Run`'s default `Dial` in `farmserve/serve.go` was the only dialer on the silence bound. The remaining `Silence` uses bound reads (`farmwire/heartbeat.go`, `farmwire/conn.go`, `farmlisten/bootstrap.go`), as the review intended.
- **F10:** `undeclaredTierParallelWayForward` has two callers, `tiers.go:354` and `config.go:479`, and both pass the key. `decodeFarmTierParallel` has one caller, `config.go:443`, which passes the new arguments.
- **F7:** `farmView.since` is set at its one constructor, `farmroute.go:71`. `machineWait` has one constructor, `farmchoice.go:238`, which sets `started`. Both `farmAfterRedial` callers handle the new condition.

I did not check the docs (`docs/gate-farm.md`, `docs/overview.md`) for any statement of the dial timeout. I left F5, F8 and F9 unchecked because they are single-site fixes with no set.

Tool calls (1): one batched `grep` over `internal` and `cmd` for the F1, F3, F7 and F10 sets. My context holds only the files already read, not the rest of the repo.

No throwaway repositories created.
