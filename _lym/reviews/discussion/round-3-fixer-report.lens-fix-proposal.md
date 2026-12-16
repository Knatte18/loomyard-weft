```yaml
lens: fix-proposal
outcome: reported
```

Lens: fix-proposal. I challenged the reviewer proposals that the fixer carried out for F26 and F27.

**[MEDIUM] The shipped language set can fall behind lym's table without failing any test**
- **Changed text:** the D3 bullet "Language facts, through named language fact sets … one of them the facts of every shipped farm language; a contract test finds each set equal to what `cmd/lym` builds from `langtable.Shipped()` for the languages the set names", and the matching new `tier0` D3 criterion.
- **Case:** someone adds a farm language row to `langtable`. The module's shipped set does not list it. The contract test compares only "the languages the set names", so it still passes. The moved farm tests (`farmkit`'s listener options, the `farmlisten` lock-file and provisioning tests) then never see the new row. Before the move, the same tests read `langtable.Shipped()` directly and would have covered it.
- **Evidence:** `internal/testkit/farmkit/farmkit.go:79` and `internal/farmlisten/state_test.go:155` take the whole of `langtable.Shipped()`. `internal/farmserve/language_test.go:48` iterates `langtable.Shipped().FarmLanguages()`.
- **What would close it:** the contract test should also check that the shipped set names exactly `langtable.Shipped().FarmLanguages()`.

**[LOW] Nothing holds each kind registry to the module's own kind lists**
- **Changed text:** "The module's farm layer declares the toolchain and dependency kind names its registries hold, and exports their lists". Also the new criterion that "fails when the module's exported toolchain or dependency kind lists differ from `langtable.ToolchainKinds()` or `langtable.DependencyKinds()`".
- **Case:** the module keeps one kind list next to several registries. Today those are `serverToolchains` and `serverDependencyKinds` in `farmserve`, plus the registries that `farmlisten/language_test.go` checks. If one registry loses an entry, the exported lists still equal lym's and the lym test passes. The old `TestKindRegistries_CoverEveryDeclaredKind` (`internal/farmserve/language_test.go:68`) and `internal/farmlisten/language_test.go:15` checked each registry against the declared kinds.
- **What would close it:** state that a module `tier0` test holds every registry to the exported lists, or that the exported lists are the registries' own keys.

I found no defect in F27's proposal. Treating a new key as a revoke is enough to protect the port: today `pinHubs` puts every revoked port into `used` (`internal/peerengine/record.go:275`), so a parked port never gets reassigned. An approval that adds a hub already pins a new port today, so new ports for every hub use a path that already exists. Each re-key spends ports until the next reboot. The existing refusal already names the way forward, a reboot, so no new step that can't be reached appears.

I created no throwaway repository.

Tool calls:
1. Grepped `internal/peerengine` and the gate and listener packages for port use, to see how pinned ports reach the hub side. My context only held the `pinHubs` and `Approve` code.
2. Grepped for `permitlisten` and the forward word's port handling, to check how a re-key's new ports reach the forward. My context did not hold that code.
