```yaml
lens: way-forward
outcome: reported
```

Task: review the plan's refusals and recovery steps through the way-forward lens.

1. **BLOCKING. Card 7, forward given up: the named step cannot bring the forward back.**
   - A forward that reaches its capped count "stops, and its cause stays", and the listener drains for it only once it holds no farm.
   - If the chosen peer's forward gives up while another live peer's farm stays connected, the listener never drains and never asks or forwards again.
   - The cause tells the operator to run the peer setup script, but a successful run changes nothing. `awaitFarmForward` keeps timing out with "re-run the same command".
   - Gate calls go to the chosen peer alone (overview, "a gate call keeps one chosen peer"), so the hub's farm stays down until the other farm disconnects.
   - Evidence: card 7 Intent (the paragraph on `keepForward`); `internal/farmlisten/forward.go:29-31`, where the drain is today's retry path; `internal/gatecli#awaitFarmForward`.
   - Fix: while the listener holds another farm, keep retrying at `RedialBackoffCeiling` instead of stopping.

2. **MEDIUM. Cards 11 and 12, fresh-offer way forward: the approval it names drops the peer's hubs.**
   - `ownUserOfferNote` and `linkFailure` both name `lym peer approve <this machine> --offer <token>` with no `--hubs` or `--slots`.
   - `Approve` replaces both. With no hubs, `pinHubs` returns an empty list, so an already approved, mutually linked peer loses every accepted hub, and its slots reset to 1.
   - Evidence: `internal/peerengine/record.go` (`peer.Hubs = hubs`, `peer.Slots = max(approval.Slots, 1)`); `internal/gatecli#reapprovalSteps`, whose comment says "An approval without them replaces both".
   - Fix: both texts say to repeat the `--hubs` and `--slots` the sender already gives.

3. **MEDIUM. Card 12, sender with no usable destination: the named offer is refused on a farm-user machine.**
   - The own-user runner must log in as the sender's operator, since card 11 writes the relay line to the operator's `authorized_keys`.
   - On a sender that also has the farm user, `runOffer` refuses any `--ssh` whose user is not `lymfarm`. An offer to `lymfarm@…` reaches `lym farm entry`, never `lym peer link`.
   - So neither `lym peer offer <this machine> --ssh <destination>` nor the refused-key way forward can link that pair, and no card edits that check or states the limit.
   - Evidence: `internal/peercli/verbs.go:107-112`.

4. **MEDIUM. Card 10, `hub` for a hub that was never paired: no reachable next step.**
   - A hub with `gate.farm.enabled` on that names the peer, but with an empty `gate.farm.listen` or no token, passes all five refusals and is listed by `hubs`.
   - `ensureFarmListener` then spawns a listener that refuses as unpaired. The runner gets "the listener, pid N, exited before it recorded itself; its output is in …", a path on another machine, and repeats the ask on backoff.
   - Evidence: `internal/gatecli/pair.go` `awaitFarmListener`; `internal/gatecli/farm.go:349-350`.
   - Fix: refuse such a hub under `hub`, naming `lym gate farm pair` from its prime.

5. **MEDIUM. Card 4, messages that still promise a start installs the hub's build.**
   - Card 4 removes the fetch, but these ways forward are on no card:
     - `internal/farmlisten#State.DownReason` (`state.go:165-167`) and `hub.newRelay` (`relay.go`): `lym gate farm pair` hands a fresh pairing, "so it runs this build's `lym`". Card 6 lists `newRelay` for its signature only.
     - `internal/farmlisten#buildCause`: names only a release or a signed deploy.
     - `internal/gatecli#listenerLeaser.Farm` (`farmroute.go:98-101`): the farm "takes runs once it runs this hub's build".
   - For a hub with no signed release, the step that now works is updating the operator's `lym` on the farm machine and rerunning the peer setup script. None of them names it.
   - Card 6's protocol bump to 16 puts every existing farm in this state.

6. **MEDIUM. Cards 3 and 4, an installed `lym` that cannot run: its way forward is stated but never printed.**
   - Card 4 says a broken installed `lym` is repaired by the peer setup script.
   - `entryFailure` words only exit 255 and exit 127. For any other exit it relies on "the entry's own line, which names its way forward".
   - A truncated or crashing binary prints no such line (exit 126, 2 or a signal), so the operator gets no next step in the one state card 4 describes.
   - Fix: name the peer setup script when stderr holds no `lym farm:` line.

7. **MEDIUM. Card 7, `forwardCause`: rerunning the script cannot free a taken port.**
   - The card drops the taken-port advice and names only the peer setup script for a refused remote forward.
   - Card 2 says a revoked peer's live session may hold its port past the script's run, and that port is then free to be pinned again. Restarting sshd ends no session.
   - The pinned range 42100–42999 also lies inside Linux's default ephemeral range (32768–60999), so another process can hold one.
   - Fix: the cause also names ending the process that holds the port on the serving machine, or the script ends the farm user's old sshd sessions.

8. **LOW. Card 6, repin with several farms: the mark may never clear, or clear too early.**
   - `repinHeld` removes the mark only once every held farm was sent the repin, but an own-user farm ignores a repin. A farm whose Hello sets no `Releases` is never sent one, so the mark stays.
   - `hub.repin` (`update.go`) removes the mark as soon as any one farm names the key as pinned, and it is on no card.
   - `report`'s cause for another pin names `lym gate farm start --repin`, which cannot work for an own-user farm. The alternative it names, `lym machine release trust`, does.
   - Evidence: `internal/farmserve/connection.go` `takeRepin`; `internal/farmlisten/update.go` `hub.repin` and `hub.report`.

9. **LOW. Card 2, a server lock still held after a minute: no next step.**
   - The script "fails, naming that pid" and says nothing more. A server still in its start probes has written no pid file, so even the pid can be empty.
   - Evidence: `internal/farmserve/serve.go` `serveHeld`, where the probe runs before the pid file is written.
   - Fix: say to end that process and run the script again.

10. **LOW. Card 12, sender with no destination: half of the step is missing.**
    - The cause names only a fresh `lym peer offer` on the sender. Nothing changes until this machine runs `lym peer approve <sender> --offer <token>`.

11. **LOW. Card 10, `gate.farm.peers` refusal: the `--set` can drop the hub's other peers.**
    - `lym config gate --set farm.peers=[<peer>]` replaces the whole list. The text should carry the names already there plus the new one.
    - Evidence: the same form in `internal/gatecli#peerCause`.

12. **LOW. Card 3, exit 127: the stated input does not reach it.**
    - The card says a farm machine without the peer setup script answers 127 because its login still runs a shell. That machine authorizes the old ssh identity, not the peer key, so the login is refused with 255.
    - Exit 127 comes from a missing `<install dir>/lym` under the forced command. The named step still works; the stated reason and the docs text are wrong.
    - Evidence: `internal/gatecli/farmssh.go:296-300`; `IdentitiesOnly=yes` in card 3.

Tool calls:
- `systemctl`, `/run/sshd` and the `sshd` strings: my context lacked what `sshd -t` needs for card 2's script. It gave no finding.
- `grep` of the release serial checks, `RefuseHubDaemonInTent`, `RedialBackoffCeiling` and the ephemeral port range: my context lacked the stored-serial check behind card 2's "heals itself" claim, the tent refusal's text and the port range.
