---
round: 1
focus:
  - "D9's `lym gate status` down reason: the diff touches only `internal/gatecli/pair.go` and doc and test files there. Settle whether a down farm's probe-failure reason reaches `lym gate status`, or whether the answer key's step is missing."
  - "`internal/farmserve/probe.go`: the closed-port probe must refuse within 1 s and fail on a hang. Settle whether the timeout, the injected address and the error paths (dial succeeds, dial times out, other error) decide as D9 says."
  - "`internal/farmserve/probe.go` readers of `/proc/swaps`, `/proc/mounts` and `wsl.conf`: settle whether the swap rule (any swap listed, header line alone passes), the drive-letter rule for `drvfs` and `9p` sources, and the `[interop] enabled=false` check (setting, never the binfmt entry) match D9 on every recording under `testdata/probes`."
  - "Namespace probe and `namespace_linux.go` (75 lines changed): settle whether the probe runs the same `Unshareflags` step, private remount, mounts and seccomp install as the runner's start, with no divergent copy, and whether the failed-seccomp line names `wsl --update`."
  - "`cmd/lymfarm/main.go`: settle whether `--probe` runs every start probe and the handshake self-check over a fixed test token, prints the handshake version on success, and keeps exit 4 (machine) apart from exit 5 (binary), including `serve`'s exit on a failed probe."
  - "Tests against the acceptance criterion: settle whether a `tier1` test covers the hung closed-port probe, a listed swap and a missing `wsl.conf` through injected paths, with Septim's `9p` line, the swap-free list and Septim's `wsl.conf` passing, and whether every probe content is a recording from `testdata/probes/sources.yaml` with source, date and version."
  - "Test economy and loosened checks in the edited existing tests (`farmlisten`, `gatecli`, `farmkit`, `ramroot` integration, `namespace_linux_test.go`): settle whether any assertion was widened or removed, and whether `probe_test.go` duplicates `probe_integration_linux_test.go` coverage."
  - "Repository rules: settle compliance with `PATTERN-lym-files` for new paths, `PATTERN-daemon-wakeups` for any new loop, `PATTERN-child-processes` for any new spawn, and `PATTERN-test-stand-ins` for the recorded-only stand-ins."
  - "Commit message figures and trailers: settle whether the message's claims (exit codes, one-second bound, handshake version) hold in the diff, and whether the change description, if present, names tooling in repository documents."
---

Seed focus for round 1 over `18ba50b15..HEAD`.
Entries name where to look; none pre-states a verdict.
