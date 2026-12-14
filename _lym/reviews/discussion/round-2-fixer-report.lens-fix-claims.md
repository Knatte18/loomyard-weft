```yaml
lens: fix-claims
outcome: reported
```

fix-claims: checking that each bound, behaviour and code fact the fix added or rewrote holds against the code at HEAD.

no findings

Claims checked and found to hold:
- D3: `primeOfHub` (`internal/machinecli/forget.go:213`) skips the Bolt checkout, resolves each child through `lymcwd.ResolveWorktree`, takes the prime's name from `fabricengine.PrimeName` and builds the location with `lymcwd.NamedWorktree`. `internal/hubgeom` already imports `lymcwd` and `fabricengine`, as `ReadAccountOverview` in `beammodes.go` shows. No file of `fabricengine`, `lymcwd` or `fabriclayout` imports `hubgeom`, so the move creates no import cycle. `machinecli` already calls `hubgeom`.
- D3 and D10: `hubgeom.ReadAccountOverview(prime)` reads through `shuttleengines.AccountKeeper` and `AccountOverview`. It returns `kept=false` when no engine keeps accounts, which backs "no bar". `UsageWindow` carries `UsedPercentage` and `ResetsAt`, which back "used share and reset time".
- D9: a move of the prime's anchor always includes the prime in `dobbyWorktrees` (`anchor.go:371-376`). `EndDobbies` with spare push, sync and orch then runs `EndSparing` under `HubOwner` (`anchordeps.go:96-101, 259`). So the claim that it "ends every `HubOwner` process but push, sync and orch" holds. `runproc` exports no record removal, only End*, List, Register and similar.
- D1: `holdReexec` (`dobbydeps.go:1055-1062`) checks `holds()` and then calls `check` with no lock, as the fix states.
- The support log's claim that `AccountOverview` already returns windows matches `accountkeeper.go:87` and `AccountUsage.Windows`.

Tool calls:
- Grep of `hubgeom`'s imports, of import cycles from `fabricengine`, `lymcwd` and `fabriclayout`, and of `machinecli`'s use of `hubgeom`. My context lacked `hubgeom`'s import list and any reverse-import check.
- Read of `dobbyWorktrees` in `internal/fabriccli/anchor.go`. My context did not show whether a move of the prime always ends the `HubOwner` records.

I created no throwaway repositories.
