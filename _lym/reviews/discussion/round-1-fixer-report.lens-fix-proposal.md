```yaml
lens: fix-proposal
outcome: reported
```

fix-proposal lens: challenge the reviewer's proposals that the fixer carried out as proposed.

Proposals challenged: F1, F2, F3, F5, F6, F7, F8, F9, F10, F13, F14.

**MEDIUM — D7, the replacing start added for F6.**
The new text reads: "otherwise leaves it to drain and returns without waiting; it then starts a listener on the new binary."
Summary: when the old listener has an active run, the new listener cannot bind the address the draining one still holds, so this step cannot be carried out.
Evidence:
- `internal/farmlisten/run.go:100` binds the listener with `net.Listen("tcp", opts.Addr)`.
- The address is the hub's single `cfg.Farm.Listen`, so the draining listener keeps it until its runs end.
- Today's `startFarmListener` (`internal/gatecli/pair.go:543-551`) calls `awaitListenerDrain` before it starts a new listener, and this is why.
- The sentence also contradicts itself: it returns without waiting, then starts a listener.
- The proposal needs a rule for the active-run case. Either the start returns without starting a new listener, and the next gate call starts one once the old listener has drained, or it states how two listeners share the address and the farm's token.

**MEDIUM — D5's bound and the migration constraint, added for F2.**
D5 reads: "the swap stays possible until every paired machine runs this build". The constraint reads: "Every receiving machine paired with the farm takes its hand step before Neve's first signed deploy".
Summary: the ordering covers receiving machines only.
- The Scope's Out list keeps a paired machine with neither a key nor a pin that "deploys and runs as today".
- If such a machine stays on a build from before this change, its start script keeps swapping the farm after every farm reboot, without end.
- The bound therefore holds only if the hand step also covers every paired machine that is not linked. Otherwise the record must state that such a machine keeps the swap open.

Evidence:
- The Scope's Out bullet, quoted above.
- `internal/gatecli/pair.go:735-745`: the old script fetches whenever the installed server differs and no server holds the lock.

**MEDIUM — D4's offer rule, added for F3.**
The new text reads: "offers that release to every connected listener whose machine holds no verified release of that serial".
Summary: some listeners hold no verified release and can never come to hold one, yet they are offered the release at every connection, with no bound stated.
- This covers a dev-stamped listener (D6, which now has Neve's own dev hubs refuse), a listener of another platform, and a listener with no key or pin.
- D6 says a failed signature or platform check "records nothing and is retried at the next offer".
- Each connection therefore re-sends the offer, which carries the release, and the receiver declines it again.
- The proposal needs either an offer that names only the serial and manifest, with the listener fetching the rest when it will install, or the listener reporting that it declines and why, so the farm stops offering.

Evidence: D6's sentence quoted above, and the dev-stamp rule in D6.

**LOW — D6's production-stamp rule, added for F7, and the broad tier 1 criterion.**
Summary: the criterion's receiver installs only when its `lym` is production-stamped. A test binary built without ldflags is unstamped, so the second listener would never install. The criterion should state that the test builds the receiver's `lym` stamped as production.
Evidence:
- `internal/testkit/lymbin/lymbin.go:107-108`: `BuildInto` with empty ldflags returns the gate's prebuilt binary, which is unstamped.
- The same function passes ldflags when they are given, so a stamped build is possible.

**LOW — D4's Hello, added for F9.**
Summary: the Hello now carries "every release it refused", and refused records last for good (`internal/farmserve/update.go:385-397`), so the list grows without bound. Only a repin clears it.
Holding the refused serials above the running one, or only the newest, would be enough for a listener's push test.

F1 holds against the code. `mirrorFiles` removes the target and recreates it with the source's modes (`tools/deploy/main.go:316-355`), so a tree mirrored once matches the canonical listing.
Out of my lens: D1's sentence "a plugin not installed there counts as matching, so a dev build or a later hand deploy holds none, and a skipped plugin does not" garbles its cause; that belongs to the consistency lens.

Tool calls:
1. Read `mirrorFiles` in `tools/deploy/main.go` and the ldflags in `internal/testkit/lymbin`, to test F1's tree hash and F7's stamp against the test builds. My context lacked both.
2. Grepped `internal/farmlisten` for how the listener binds, to test F6's two listeners. My context lacked it.

I created no throwaway repositories.
