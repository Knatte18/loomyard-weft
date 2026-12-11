---
round: 2
focus:
  - "In internal/gatecli/farmattempt.go, runFarmAttempt gathers the run's own language and then the extra-language groups under one dependency deadline; settle whether a deadline that passes while gathering any extra-language group makes the attempt fall back as the runFarmAttempt doc comment and internal/gatecli/farmdoc.go say, rather than logging and sending the run to the farm without those dependencies, and whether a test in internal/gatecli/farmattempt_test.go reaches that path."
  - "In internal/farmlisten/dependencies.go, DependencySource.run starts the toolchain program with exec.CommandContext and reads it with cmd.Output; settle whether the dependency deadline returns the call even when a child of that program (such as a git started by go mod download) still holds the stdout or stderr pipe, so neither the gate call nor its farm lease hangs."
  - "The decision record's fourth goal section asks to bound the dependency step with a deadline and to give the fetch a client with a timeout; settle whether the DependencySource built in runFarmAttempt's tree (internal/gatecli/farmattempt.go) uses a fetch client that cuts off a server stalling before it answers, or whether the record carries a ruling that accepts leaving DependencySource.Client nil."
---

The three entries cover the open sites from round 1: the extra-language deadline path, the toolchain pipe hold past the deadline, and the fetch client the record asks for.
