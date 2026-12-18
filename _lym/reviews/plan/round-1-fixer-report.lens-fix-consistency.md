```yaml
lens: fix-consistency
outcome: reported
```

Checked the fix's change set for agreement with its sibling cards, rows and cross-references.

1. **MEDIUM**: card 8 `UnitStarts` paragraph, card 10 Intent (the `Outside` lines), card 12 Intent (the `Outside` lines). `Outside` is also returned where no unit exists, and the callers then report a unit that isn't there.
   - `OwnUserServer` lists "a unit not active while `ownUserServes` reads a server reads `Running` and `Outside`" ahead of "a unit not loaded starts directly", so a unit that isn't loaded, with a server running, reads `Outside`.
   - `PeerService` checks the lock "on every path but an active unit", which includes a machine not `Booted`, `ErrNoUserBus` and a unit not loaded.
   - Card 12 then says "its unit stays enabled and not started" and "the unit takes over at the next boot". Card 10 says the unit "takes over at the next boot". On a machine that never ran `lym peer start`, or has no systemd, both are false.
   - Card 12's own ImpactSummary says "its farm-server rule is unchanged where no unit exists". Today that machine reports plain running.
   - F3's fix asked for the outside check "before a unit start" and a fall-through for "a unit not loaded".
   - A fix would set `Outside` only where the unit is loaded and not active. Elsewhere it would read plain `Running`, or take the direct start.

2. **LOW**: card 10 **Uses:** still lists `plan:lymnet/testkit/farmkit#Systemd.NoBus`. The fix removed card 10's only `NoBus` row, and no card 10 text uses it now; the `NoBus` rows are in card 8's `TestUnitStartsChooseTheUnitOrTheDirectStart`.

I made no tool calls and created no throwaway repositories.
