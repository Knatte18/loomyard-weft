```yaml
lens: guard-reach
outcome: reported
```

Guard-reach review of the plan's added guards, refusals and branches: I found no defect.

Per guard:
- **Card 3, `DecideSharedType` with outcome `SpreadSharedType`:** reachable. The dotnet scope kind sets `wholeAcrossProjects: true` (`internal/gatecli/scopekind.go:64`), and `narrowTiersByDir` is the only site of the condition (`internal/gatecli/scope.go:801`). No unguarded copy exists elsewhere.
- **Card 3, `DecideTierShare` outcomes `TierShareKept`, `TierShareEmpty`, `TierShareFilteredNoTest` and `TierShareFilteredEmpty`:** reachable. Each matches a state the current code passes through: the early return in `shareUnderTierFilter` (`internal/gatecli/dotnetscope.go:81`), the filtered no-test return (`dotnetscope.go:96-97`) and the empty-share rule (`scope.go:807-812`). `shareUnderTierFilter` has one caller (`scope.go:807`), so moving the empty-share rule into it leaves no unguarded copy. Filter facts that are read only once a filter applies have zero values only on branches decided before they are read.
- **Card 10, the new `PeerUnlisted` row of `TestFarmBar`:** reachable. It copies the `PeerSSHUnmatched` row's fields, so `farmBar` reaches `peerCause` through `farmcore.RunBar`'s `BarNoPeer` with the farm switch on. `peerCause` renders "%s names %s, which this machine approves no peer of" (`internal/gatecli/farmpeer.go`, case `PeerUnlisted`).
- **Card 10, the widened `PeerSSHUnmatched` want:** reachable. `peerCause` renders "…matches %d of the peers … and %s is unset" with the `gate.farm.peers` key name (`farmpeer.go`, case `PeerSSHUnmatched`).
- **Card 10, the `TestFarmPair` refusal of `ssh://alice@127.0.0.1:1`:** reachable through the same branch as the root case. `resolveSSHTarget` refuses any user other than the farm user (`internal/gatecli/farmssh.go:147-151`), with the text `logs in as %q, and the farm's server runs as the farm user %s, never as root`. The card's substring is a prefix of that text with alice filled in. The no-token state follows from the same path the root case already asserts.
- **Card 10, own-user skips moved into a subtest:** `farmkit.SkipInsideFarmRun` and `requireSubordinateIDs` called on the subtest's `t` skip only that subtest, as D4 requires.

Calls I made beyond my context:
- I grepped `internal/gatecli` production files for "logs in as" and `wholeAcrossProjects`, to find the non-farm-user refusal and the kinds that set the shared-type flag.
- I read `internal/gatecli/farmssh.go:130-160`, the text and condition of the refusal card 10's alice case reaches.
