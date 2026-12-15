```yaml
lens: fix-proposal
outcome: reported
```

Task: as the fix-proposal lens, find concrete cases where the reviewer's proposals that the fixer carried out go wrong.

Findings:

1. **MEDIUM** (D4 serving-off/revoke text and D7 keep-off text): "reports a cap of 0" uses a value the wire protocol already uses for something else.
   - The text in question is D4's "reports a cap of 0 to every peer's listener" and D7's "it answers that Provision with a down cause naming the keep-off and reports a cap of 0" and "A connected peer that reports a cap of 0 … counts as unable to take the run".
   - In `farmwire`, 0 slots is already a special value. A lease request with 0 asks for every slot (`internal/farmwire/runmessages.go:39`), and a Handoff with 0 "names none" (`internal/farmwire/messages.go:203`).
   - Concrete case: a run that asks for every slot meets a peer whose queue report says `Slots: 0` (`internal/farmserve/scheduler.go:379`). Nothing in the record says whether that means "unable" or "unknown or every".
   - Today's queue report also carries a `Hold` field (`scheduler.go:379`), and `ProvisionState` carries `Ready: false` with `Down`. Either is a signal that does not overload 0. The record should name the field it uses.

2. **LOW** (D7's "a `farm` run fails the same way", from F6's proposal): a short `serve off` on a peer now fails `farm` runs on its senders instead of holding them.
   - Before this change, `farm` "waits for any connected listed peer".
   - Concrete case: an operator turns serving off and back on to drain for maintenance. Every `farm`-mode run of every sender whose only listed peer is that machine now fails at once.
   - The wait end the review asked for covers a peer that never leases. It does not tell that apart from a pause that ends.

3. **MEDIUM** (outside this lens, since F1 was fixed differently): a loopback port pinned "for each hub it accepts from the peer" is keyed by origin.
   - D4 names hubs by origin repository. Two hubs on one sender that share an origin, such as two clones of one repository, both ask `port &lt;origin&gt;` and get the same port.
   - The second listener's `-R` then fails under `ExitOnForwardFailure=yes` (`internal/gatecli/farmssh.go:353-358`), so that hub's forward never holds.

4. **LOW** (D3 "the D1 entry whose SSH destination equals `gate.farm.ssh`" and the matching acceptance row): plain string equality can miss a match.
   - `gate.farm.ssh` takes URL form, as in `ssh://lymfarm@farm.lan:2222` (`internal/gatecli/farm_test.go:998`).
   - An offer that names the same machine as `lymfarm@farm.lan` with a port, or by address, would match no entry. The carry-over would then refuse with `gate.farm.peers` as the way forward even though the machine is approved.
   - The record should say the comparison is on a normalized destination (user, host, port).

5. **LOW** (D6's "makes a runner's stores owned by that runner's subordinate id", which carries out F4's proposal of storage that subordinate ids can read): the stores sit on the operator's disk under the user state dir, owned by subordinate uids.
   - The operator cannot remove or clean them from outside the server's user namespace.
   - The record names no step that removes a peer's stores, for example on revoke, and no way forward for the operator to delete them.

Throwaway repositories created: none.

Tool calls:
- Read `farmwire/dependency.go` Language, the langtable row names and the farmlisten Toolchain builders, to check that a Provision names the hub's language row, since my context lacked the Language type's definition.
- Read the same files again for the Language doc and the row names, because the first grep pattern missed the row names.
- Grepped `Slots` across farmwire, farmserve and farmcore, to check what a slot count of 0 already means on the wire, since my context lacked the queue report and run messages.
