```yaml
lens: code-correctness
outcome: reported
```

Fork lens code-correctness: I ran each changed function and branch with concrete inputs and checked the results.

**Per function or branch: the case I ran, correct or not**

- `gatecore.WatchPathsShares` (internal/gatecore/watchpaths.go:308–329):
  - `Narrows: false`: returns nil, nil. Correct.
  - `Narrows: true` with empty `Tiers`: returns nil, nil. Correct.
  - `ChangeRead: false` with tier5: `{5: Whole}` and the "cannot be read" line. Correct.
  - `Touched: "lymnet/farmserve/update.go"`: `{5: Whole}` and the "touches" line. Correct.
  - `Touched: ""`: `{5: {}}` and the "runs no test" line. The share is correct, but the line can be false (finding 1).
- `gateslot.Tier.WatchedChange` (internal/gateslot/tiers.go:536):
  - nil `WatchPaths`: returns "", false. Correct.
  - nil `paths`: returns "", false. Correct.
  - `["src/docs/a.md", "docs/a.md"]` against `docs/*`: returns "docs/a.md", true. Correct.
- `decodeTier`'s watch_paths check (internal/gateslot/tiers.go:578): `path.Match("lymnet/[", "")` returns ErrBadPattern because Go checks the rest of the pattern before it returns false, and the config_test row pins this. `*[` also errs, and an empty pattern list passes. Correct.
- `withWatchPathTiers` (internal/gatecli/watchpaths.go:20):
  - The request has already been through `withGateScope`, and the targets, `--all` and marked routes return before the call. Correct.
  - A key of scope all called with `--diff`: `Narrows` is false, so the scope is left as it is. Correct.
  - Unread change (an error, or no parent branch): the tier runs whole. Correct.
  - Read change with no diff: the share is empty and nothing runs. Correct.
  - `sc.tiers` nil with `sc.whole` true: the map is cloned and initialised, and tiers without watch_paths keep `sc.whole` through `forTier`. Correct.
  - Empty share under `--no-carry` or `carry: false`: the tier runs whole while the call prints that it runs none. Wrong (finding 1).
- `computeScope`'s new tail (internal/gatecli/scope.go:344–348): a derive error is returned unchanged, and on success the watch shares overwrite the derived share. Correct.
- `planTierRuns` and `scopeInvocations` with the empty share (internal/gatecli/tiers.go:382–389):
  - With `whole` false, no modules and `noTests` false, it returns no invocation, so `recordPass` writes no green entry and a later carry cannot stand on it. Correct.
  - A command without `{targets}` reaches `len(sc.modules)==0` first and runs nothing. Correct.
- Deploy release gate (tools/deploy/main.go:120–128):
  - A non-signing deploy skips the gate. Correct.
  - A non-zero exit returns the error, writes no release and starts no listener. A non-signing deploy also starts none, so no new inconsistent state. Correct.
  - A refusal for an undeclared `release` key gets the wrong way forward (finding 2).
- `taskChangePaths` used for watch_paths (internal/gatecli/scope.go:530): a merge-base error logs a Warn whose wording does not fit this use (finding 3).

**Findings**

1. **LOW**, design. internal/gatecli/watchpaths.go:260–269, with internal/gatecli/tiers.go:159 and :382.
   - Summary: an empty watch_paths share still runs the tier whole under `--no-carry` or `carry: false`, while stderr says the call "runs no test of tier5".
   - Evidence: `planTierRuns` sets `tier.NoCarry = tier.NoCarry || request.noCarry` at line 159. `scopeInvocations` then takes `case sc.whole, tier.NoCarry: return runsWhole` at line 382, before the `len(sc.modules)==0` case at line 388.
   - Effect: the line `WatchPathsShares` prints is false, and the documented rule that the tier "runs no test of it otherwise" does not hold for those calls.
2. **LOW**, design. tools/deploy/main.go:684–686.
   - Summary: the release gate's failure message always says "fix what it reports, land the fix, then deploy again", even when lym refused the call because the hub declares no `release` key.
   - Evidence: internal/gatecli/doc.go:70 says an unknown key is refused naming `lym config gate`.
   - Effect: in the window the decision record opens, every signing deploy ends with this way forward. The fix there is declaring `gates.release` from the prime, and no landing helps.
3. **NIT**, consistency. internal/gatecli/watchpaths.go:252 with internal/gatecli/scope.go:532–541.
   - Summary: an unreadable merge base logs "…to rank the change under gate.tiers.<tier>.watch_paths; the key keeps its watch_paths tiers whole".
   - Effect: nothing is ranked here, and the tiers are not "kept"; they are forced to run whole.

Tool calls:
1. Read `scopeInvocations` (internal/gatecli/tiers.go:356–396) and grepped tools/deploy/release.go for the drain logic and `readHubFarms`. My context had neither how an empty share plans its invocations nor how a failed deploy leaves listeners.

I created no throwaway repositories.
