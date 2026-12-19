```yaml
lens: fix-claims
outcome: reported
```

fix-claims lens: I checked each sentence the fix added or rewrote against the code at HEAD.

**MEDIUM: "(the same background)" names the wrong background**
- **Changed text:** the new sentence in D4's `lymnet/farmserve` tier1 paragraph: `` `TestOwnUserModeRefusesAMachineThatLacksItsNeeds` keeps one case through the real mode (the same background): ``
- **Problem:** The sentence just before it, about `TestAFarmUserServerTakesOnlyAVerifiedNewerSharedRelease`, names `pattern/PATTERN-lym-release.md`. So "the same background" reads as that file. The own-user test is cited in `pattern/PATTERN-gate-farm.md` instead.
- **Evidence:** `pattern/PATTERN-gate-farm.md:36` says: "`TestOwnUserModeRefusesAMachineThatLacksItsNeeds` in `lymnet/farmserve` holds that." Decision record, D4: "a case per check `pattern/PATTERN-lym-release.md` names: the pin, a newer serial, no refusal and the plugin's tree hash."
- **Fix:** Name `pattern/PATTERN-gate-farm.md` directly.

The other claims hold:
- **"a machine that cannot start a runner is refused"** matches the cited clause at `pattern/PATTERN-gate-farm.md:35`: "A machine that cannot start a runner so serves no peer."
- **"`ownUserNeeds` and `ownUserRefusal` in `lymnet/farmserve/ownuser.go` are already pure"** holds. Both only wrap `cause` with `fmt.Errorf` (`lymnet/farmserve/ownuser.go:86-98`).
- **"No D2 table takes them"** agrees with D2's `lymnet/farmserve` list now that the own-user bullet is gone.

No throwaway repositories created. No further tool calls made.
