# Relevant files

- `docs/gate-farm.md` — the farm's user doc: pairing, peers, the setup scripts, own-user mode, transports and slots that Part 2 changes
- `pattern/PATTERN-gate-farm.md` — the farm run's sandbox and approval clauses and the tests that hold them
- `pattern/PATTERN-lym-release.md` — the release install rule D16's channel keeps
- `pattern/PATTERN-test-isolation.md` — what `tmuxkit.Main` does, which the module's test main mirrors
- `pattern/PATTERN-cli-cobra.md` — the `lym farm` modes run ahead of the root, and `peercli`'s dependencies
- `pattern/PATTERN-leaf-packages.md` — `farmcore`'s closed import set and `fswatch` as sole fsnotify owner
- `pattern/PATTERN-code-conventions.md` — named constants and no hard-coded choice
- `pattern/PATTERN-tolerant-records.md` — the record rewrite rule D4's counterpart keeps
- `go.mod` — lym's module path, which the network module's path must not lie under
- `internal/farmserve/serve.go` `DefaultSlots` — the server's default slot count D14 prints beside the sum of caps
- `internal/gateslot/farmlease.go` `FarmLease` — the client side of a farm run, which stays in lym
- `internal/gaterun/attempt.go` `Attempt` — the gate attempt lym's job implementation builds on
- `internal/agentname/agentname.go` `StrandNameEnv` — the strand variable the approve refusal reads
- `internal/farmserve/ownuser_linux.go` — own-user mode's subordinate id mapping through `newuidmap`
