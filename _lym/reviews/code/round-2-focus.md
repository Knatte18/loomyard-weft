---
round: 2
focus:
  - "Language seam: in internal/farmlisten (dependencies.go, provision.go), internal/farmwire/dependency.go, internal/gatecli/farmroute.go and internal/farmserve (language.go, runner.go), is each language's behaviour chosen from a table keyed by language, as PATTERN-code-conventions and the amended board entry ask, and does the Design decisions text of _lym/landing/summary.md match what adding a further language takes?"
  - "SDK selection: which directory is the .NET SDK version read in (internal/farmlisten/provision.go CallerToolchain, internal/farmlisten/socket.go serveClient, internal/gatecli/pair.go, farm.go and farmattempt.go), and what happens to a run from a worktree whose global.json selects another SDK than the listener provisioned?"
  - "Restore state: what happens to a .NET worktree that was never restored, or whose obj/project.assets.json is older than its project file and has no packages.lock.json, from internal/farmlisten/dependencies.go worktreePackages through the farm run to the local fallback?"
  - "Dependency walk: how does worktreePackages treat an unreadable directory or an undecodable lock or assets file, test fixtures included, and can any skip send a run with packages missing?"
  - "Tests: check that tests catch the loss of the tied-child marker token (internal/gaterun/child.go newChildMarker) and of the order that installs a NuGet package's marker file after its other files (internal/farmserve dependency receive), and that every assertion widened or made conditional since the review base, including disk=read-only in internal/farmserve/namespace_integration_linux_test.go, carries a Loosened-Check trailer with a measured cause."
  - "Change description: do the Door and Blast radius lines of the Merge danger section in _lym/landing/summary.md cover the farm protocol and runner flag changes, the tied-child marker every local gate run uses and the vstest routing in internal/gatecli?"
---

The entries follow the areas where this round's gating findings and their neighbouring changes lie.
