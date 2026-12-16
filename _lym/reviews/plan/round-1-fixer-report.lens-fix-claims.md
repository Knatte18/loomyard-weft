```yaml
lens: fix-claims
outcome: reported
```

Task: check the claims the fix added or rewrote against the code at HEAD.

No findings. I checked these claims against the code:

- `handoff.sock` is `lymdirs.FarmHandoffSocketName` (`internal/lymdirs/dirs.go:609`), and the socket sits in the install directory (`internal/farmserve/handoff.go:41`).
- `farmExitUsage = 2`, and `farmExitUnknown` prints the `lym farm: unknown mode` line (`cmd/lym/farm.go:57`, `:198-202`). Card 3's exit-2 claim holds.
- `runList` already lists a peer in both `Peers` and `Revoked` as approved alone (`internal/peercli/list.go:41-45`). Card 2's claim holds.
- `pinHubs` counts only the kept hubs' ports plus `Revoked` ports (`internal/peerengine/record.go:229-249`), so F4's premise and card 2's fix hold.
- The names the plan cites exist: `Dirs.RecordPath` with `recordLockSuffix` (`dirs.go:13`, `:41`, `:46`), `TestDownReason`, `State.DownReason`, `connectedRow`, `FarmBarLine`, `execution.farmThrottle`, `hubThrottle`, `Redialing`, `AwaitsFirstDial` and `TestListenerLeaserFarm_AFarmOfAnotherPeerThanTheChosenOneIsRefused`.
- The first words of `DownReason`'s no-farm text (`internal/farmlisten/state.go:155`) are "no farm is connected; way forward: it connects once `lym gate farm start`". Card 8 says that opening stays and a sentence is added, which holds.
- `farmcore.ParseDestination` returns an `Endpoint` with `User`, so card 2's login-user test works.

Not checked, outside what I could read in six calls: that sshd ties unix-socket forwards to `port-forwarding` (the review itself marks this unverified), and the `answerHandoff` peer-name behaviour.

Calls made, with the reason each was needed:
1. A grep for `handoff.sock`, `answerHandoff`, `Revoked` in `list.go`, the cited symbols and `MakeOffer`. My context held none of the code behind these names.
2. A grep of `state.go` for the no-farm text, a read of `pinHubs`, and greps for `ForwardState`, `Redialing` and `AwaitsFirstDial`. My context had no code for the drain and port claims.
3. A read of `list.go:25-60`, plus greps for `FarmHandoffSocketName` and the lock suffix constants. I needed the `runList` skip, the socket name and how the record lock's path derives.

I created no throwaway repositories.
