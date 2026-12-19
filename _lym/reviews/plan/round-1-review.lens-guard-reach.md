```yaml
lens: guard-reach
outcome: reported
```

Guard-reach lens: whether each guard, refusal or branch a card adds can be reached, and whether its guarded site recurs unguarded elsewhere.

**Per guard, reachable or not**

- **Card 2, `DecideSharedType` → `SpreadSharedType`:** reachable. A dotnet kind sets `wholeAcrossProjects` (scopekind.go:64), and a derived share can hold more than one module (scope.go:801).
- **Card 2, `DecideSharedType` → `SpreadOneProject` with `WholeAcrossProjects` false:** reachable. The rust and import kinds reach `narrowTiersByDir` through `kind.diffShare` (scopekind.go:67, 72; scope.go:746) without that flag.
- **Card 2, `DecideFilteredShare` → `FilteredShareKept` for a whole share:** reachable through `sharedTypeShare` and `dotnetShare`'s whole fallback (dotnetscope.go:63). A share that is both whole and `noTests` cannot occur, because `dotnetShare`'s switch and `sharedTypeShare` set only one of the two. So putting the whole check first changes nothing.
- **Card 2, a share that already selects no test → `FilteredShareKept` with a shared build, `FilteredShareEmpty` without:** reachable. `dotnetShare`'s NoTestClass (dotnetscope.go:66) and `importDiffShare` (importscope.go:84) both feed `narrowTiersByDir`.
- **Card 2, `FilteredShareKept` for no module, no `{filter}`, no filter, or `AnySelected`:** each is reachable (dotnetscope.go:81-93). Rust and import shares carry modules with no class terms, so they always land on `AnySelected`. The function runs for every kind, not only dotnet.
- **Card 2, `FilteredShareNoTest` / `FilteredShareNoTestEmpty` and the "selects none of the test classes" line:** reachable, for a dotnet share whose tier filter selects no class (dotnetscope.go:95-96). The kept scope-flow segment with `TestCategory=Slow` reaches it.
- **Card 2, the same `noTests &amp;&amp; !tier.SharedBuild` state on the computed-scope path:** recurs outside the card. See finding 1.
- **Card 5, `TestCounters` `boundary` = `startInvocation` / `replaceInvocation`:** both methods exist (counters.go:699, 707), so both branches are reachable. `replaceInvocation` needs a `trxResults` argument the card's row shape does not carry. See finding 2.
- **Card 10, new `TestFarmBar` row (`PeerUnlisted` with `Unapproved`):** reachable. `peerCause`'s `PeerUnlisted` branch with non-empty `Unapproved` joins the names (farmpeer.go:136-138). It is reached through `farmcore.RunBar`'s `BarNoPeer` once the farm switch is on.
- **Card 10, widened `PeerSSHUnmatched` want:** reachable. farmpeer.go:127 prints "matches %d of the peers this machine approves by user, host and port, and %s is unset", and `%s` is `keyName(gateslot.FarmPeersKey)`.
- **Card 10, `TestFarmPair` refusal of `ssh://alice@127.0.0.1:1`:** reachable. farmssh.go:148 refuses any user other than the farm user with "logs in as %q, and the farm's server runs as the farm user %s, never as root". It refuses before pair writes anything, as the root case does (pair_integration_linux_test.go:161-167).
- **Cards 1 and 14, the "run once more, then ask the parent" branch around the `tier1` measuring call:** reachable, since any failing tier-1 run reaches it. It guards nothing that recurs elsewhere.

**Findings**

1. **LOW**, class consistency. Location: `_lym/plan/02-tier-share-rules.md`, `internal/gatecli#narrowTiersByDir`.
   - **Summary:** the decision on a share that selects no test, for a tier without a shared build, also sits in `tiers.go`. Card 2 moves only `narrowTiersByDir`'s copy into `DecideFilteredShare` and does not say the other one stays.
   - **Detail:** on the computed path (`diffScopeByDir`, used by the dotnet derive, import and rust scopes), the same state reaches tiers.go:200 ("the scope selected no %s, so %s runs whole") and `scopeInvocations`' `case sc.noTests &amp;&amp; tier.SharedBuild` / `case sc.noTests` (tiers.go:384-386). After the card, gatecore holds one outcome of this state (empty) and gatecli another (runs whole), and the card's "the empty-share rule leaves `narrowTiersByDir`" reads as the whole rule moving.
   - **Evidence:** scope.go:810, tiers.go:200, tiers.go:384-386, dotnetscope.go:48 and 111, importscope.go:63, rustscope.go:40.
   - **Fix:** have the Intent state that the run-planning rule in `tiers.go` stays as it is, and why: the diff path empties the share before planning, while the computed path runs the tier whole.

2. **LOW**, class consistency. Location: `_lym/plan/05-reader-tables.md`, `internal/gatecli#TestCounters`.
   - **Summary:** the new `boundary` field names `startInvocation` or `replaceInvocation`, but `replaceInvocation` takes a `trxResults` argument. The source row passes `trxResults{counts: tierCounts{discovered: 1, passed: 1}}`, and that value alone makes its want `{discovered: 1, passed: 1}`, so the row shape cannot express it.
   - **Detail:** the source test also calls `startInvocation` before writing `Total tests: 9`, a step the card's row sequence leaves out. That changes no outcome on a fresh counter.
   - **Evidence:** counters.go:707-720; `TestVSTestCounterInvocationClosesAnOpenSummary` in counters_test.go, its row "AResultsFileThatReplacesTheInvocation" and the loop body's `vstest.startInvocation()` before the first Write.
   - **Fix:** give the row a `boundary func(*vstestCounter)` as the source test has, or a results field beside the boundary name.

**Tool calls**

- `assignShare`, the writers of `noTests` and the `diffScopeByDir` callers: the manifest lacked the other paths that reach the `noTests` state.
- tiers.go:190-220 and 378-392, the `narrowTiersByDir` caller, and the `diffShare` kinds: needed to see where the guarded state recurs, and which kinds reach `DecideSharedType`'s false branch.
- `peerCause`, the pair user refusal and the `vstestCounter` methods: needed to see whether card 10's wants and card 5's boundary names can occur.
- The `TestVSTestCounterInvocationClosesAnOpenSummary` body, `startInvocation` / `replaceInvocation`, and `keyName`: needed for card 5's row shape and card 10's key text.
- The pair refusal text in `farmssh.go`: needed to confirm card 10's alice refusal text exists in production.

I created no throwaway repository.
