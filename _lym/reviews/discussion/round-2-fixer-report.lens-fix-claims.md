```yaml
lens: fix-claims
outcome: reported
```

Task: check that the claims the fix added hold against the code at HEAD (lens fix-claims).

**1. MEDIUM: D15, "A machine that starts neither after such an install keeps today's peer service until its next gate call, `lym peer join` or boot."**
- **Summary:** not every gate call starts a farm listener, so "its next gate call" overstates when the peer service gets restarted.
- **Evidence:** `startPendingListener` (`internal/gatecli/farmchoice.go:513`) returns without starting anything in two cases. One is a call that has a local candidate and is not farm-first. The other is a call where no farm waits on a draining or missing listener. Its doc comment says "It acts only for a run with no local candidate or a farm-first run."
- **Effect:** a machine whose listener installed the release and then drained can make many gate calls that run locally and still keep today's peer service. A true wording is "until a gate call next starts its listener, or `lym peer join` or boot".

**2. LOW: D6 Rationale, "since neither Tailscale nor SSH tells apart the processes at its ends."**
- **Summary:** this is true of Tailscale and too wide for SSH.
- **Evidence:** D5 has SSH admit only the holder of this machine's key for that peer, through a key line restricted to one forced command, and it pins the host key. The relay attack in finding F1 also rests on a tailnet address, not on an SSH session. D3's own Rationale makes the claim for Tailscale alone.
- **Effect:** the encryption rule itself is unaffected; only the stated reason is wrong for SSH.

**Claims checked that hold:**
- **Deploy paths:** `tools/deploy/main.go` returns after the install with no release key, on a failed release gate and when HEAD moved. The new `lym` is put in place before the release gate and the signing.
- **Release already current:** `Decide` answers `DecisionCurrent` for a release another installer put in. `receiveRelease` then signals no install, so today's peer service does not restart.
- **Other installers:** `farmlisten` and the own-user server both call `lymrelease.Install`.
- **Layering:** `PATTERN-network-module` lists `farmlisten` in the network layer and `farmserve`, which holds the unit code, in the farm layer. The first may not import the second.
- **Own-user server:** its first process runs before `EnterOwnUser` makes the namespaces. After an install that same first process is replaced by the installed `lym`, so the new build's code does run there.
- **`farmwire` today:** it authenticates frames with a keyed MAC and does not encrypt them.

**Tool calls:**
- Read parts of `internal/gatecli/farmchoice.go` and `internal/gatecli/pair.go`, since my context did not show when a gate call starts the listener.
- Read `lymnet/farmlisten/drain.go`, the `PATTERN-network-module` background and the imports of `farmserve`, since my context lacked the drain behaviour and the exact layer lists.

I created no throwaway repository.
