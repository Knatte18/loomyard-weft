```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: challenge the reviewer proposals the fixer carried out as proposed.

1. **MEDIUM. `05-farm-offers-release.md` steps 2 and 3 (F5's proposal, plus the fixer's "A second receiver, joined the same way").** `joinHub` cannot serve both receivers.
   - It always pairs as hub `"two"` (`internal/farmserve/update_integration_linux_test.go:141`).
   - A pairing of a hub the server already serves replaces that hub's pairing for its next dial (`internal/farmserve/serve.go`, `server.join`, `d.replace`).
   - So step 3's join takes over step 2's pairing, and step 6's "The first receiver, reconnecting, is offered nothing" cannot happen, because the farm now dials the second receiver's address.
   - Card 2's `joinHub` change needs to take the hub name as well as the release machine, with a distinct name per receiver.

2. **MEDIUM. `02-listener-reports-and-pushes.md`, the nil `Options.Release` sentence (F8's proposal).** It ends "and `BuildDown` names that this machine holds no verified release", with no condition on the builds.
   - Read as written, a hub with a nil `Release` and the same build as the farm gets `BuildDown`, so `DownReason` marks it down.
   - F8's own premise names that outcome as the defect ("report would set BuildDown on every such hub").
   - It also disagrees with step 6 and with the new "returns true when it pushes or when the build id differs".
   - The clause needs "when the Hello's build id differs from `own`".
   - Calling such a machine "unlinked" also reaches step 5: an empty key differs from any pin, so `ReleaseDown` would be set on a pinned farm. Step 5 should apply to linked machines only.

3. **MEDIUM. `04-farm-takes-pushed-release.md`, the `ACallerOfAnotherBuild…` bullet (F4's proposal).** The subtest still times out after the `checkInstalled` replacement.
   - It waits on `farmOf(built, "takes this hub's build once its active runs end")` (`update_integration_linux_test.go:291`), which is the old update path's `Down` text.
   - Under card 4 the second listener pushes instead, and card 2 step 3 words that `Down` as the farm "taking this machine's release of that serial once its active runs end".
   - The bullet needs to change that wait string too.

Outside my lens: the same kind of mismatch may affect the unchanged start-probe-failure subtest. It waits on `Down` for "its start probes failed…", but a refused serial is not pushed again, so the cause would reach `ReleaseDown` only.

I found nothing wrong in how F2, F6, F7, F11, F12, F14 and F16 were carried out, or the proposed parts of F10.

Throwaway repositories created: none.

Tool calls:
- grep of `serve.go`, `pairings.go` and `dial.go` for hub pairing handling: my context did not show what a second pairing of one hub does.
- `sed -n 355,420p internal/farmserve/serve.go`: my context did not show `server.join`.
