```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposed changes that the fixer carried out as proposed (F2, F3, F7, F8, F9, F10).

**1. MEDIUM: F3, the new subtest `HostedGateHoldsTheBoardAloneUnderAHubPause` in `internal/loomcli/pusherfamily_integration_test.go`**

The proposal tests only `pusherNetworkContext`, so half of F3's premise stays open: nothing drives `runPusherInProcess`.
- Delete the `if t.Kind == runpusher.KindBoard { deps.PauseHolds = ... GateCoveredContext(network) }` block in `pusher.go`.
  - The board then keeps the `NewDeps` default, `pauserecord.GateCovered()`, which reads the host's installed gate instead of the carried one.
  - The new subtest still passes.
- A wrong `prime`, or a `network` value that never reaches `pusherVerbDeps`, also passes.

That block is what holds the hosted board push under a hub pause. The fixer's red check broke only the `ExemptAll` argument.

**2. LOW: F7, `internal/runpusher/doc.go`, the "# Starting" section**

The rewritten opening sentence no longer says `Start` spawns anything. The later sentence "The spawn is detached and runs in the hub's Bolt directory." now has no antecedent. It also reads as covering the goroutine case, which spawns nothing and is only described two sentences further on.

**3. LOW: F3, `_lym/landing/summary.md`, "## Tests"**

The section does not mention the added subtest, although the package's test count was raised for it. Its only `loomcli` line still says "The `loomcli` tests pass a background context for the push calls."

F2, F8, F9 and F10: I built no case against them.

Throwaway repositories: none created.

Tool calls:
- grep for the gate installers in `beamcli`, `tendercli/gate.go` and `cmd/lym`: my context did not show which pause gate the dobby installs, which F8 and F10 depend on.
- read of `tendercli/gate.go` (`InstallNetworkGate`, `heldByPause`) and grep for its caller: my context showed only part of the gate's exemption logic. It did not settle whether the dobby's own gate holds under a hub pause, so I raised nothing on that.
