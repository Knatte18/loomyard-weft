```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out.

Proposals checked: F1, F2, F3, F4 (the second alternative), F5, F6 and F7.

**LOW: F3's change in `09-link-channels.md` leaves channel dispatch with no consumer and no test**
- **Changed text:** "`ProvisionChannel` takes the second ... It claims no frame type, so its `Frames` is empty and it has no `Receive`."
- **What breaks:** the card's one channel now takes no frames. Nothing in the plan exercises `hub.control` handing a claimed frame to a channel's `Receive`, or `Run` refusing a doubled or listener-read type.
  - Card 9 still declares both behaviours (lines on `Options.Channels` and `Run`).
  - Its test list covers only `Open` calls and the toolchain sends.
  - Before the change, the kit listener's `FrameProvisionState` frames would have gone through that dispatch.
- **Consequence:** an implementation that drops every unclaimed or claimed frame passes every gate, yet D2's "a later consumer adds a channel and no change to the network layer's code" rests on it.
- **Possible remedy:** one assertion or row in `relay_test.go`, where `TestProvisionIsSentOnlyToAFarmOfThisProtocol` moves, using a channel that claims a type from 64 up and receives it.

The other proposals held: I built no failing case for F1, F2 or F4–F7.

Outside my lens: the `Dependency.Version` comment (`internal/farmwire/dependency.go:36-37`) names `WheelVersion` and `NPMTarballVersion`. Card 8 puts that type in `lymnet/farmwire` while the two functions go to `farmlang`, which is the same kind of mention F7 removed from `doc.go`.

Tool calls (1 of 6):
1. One `sed`/`grep` over `_lym/discussion/decision-record.md` (D2 and channel lines) and the `Dependency` doc comment in `internal/farmwire/dependency.go`. My context lacked both, and I needed them to check F3 against D2 and F7 against what the wire type's docs already say.

I created no throwaway repository.
