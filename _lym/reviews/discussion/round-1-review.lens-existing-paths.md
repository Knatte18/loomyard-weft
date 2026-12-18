```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced every path that writes, resets or reads the state D1 to D5 change.

**Paths traced, per decision**

- D1, meeting record, open-link writer `link()` (`lymnet/peerservice/link.go:172-174`): survives. Linked and Mail are set when the link opens.
- D1, meeting record, close writer `dropLink` (`link.go:221-234`) on a clean stop or `ErrInstalled` (`discovery.go:379-387` waits for `linkWork`): survives. The close is recorded.
- D1, meeting record, death of the peer service without a clean stop (SIGKILL, OOM, power loss) and the restart path: **breaks**. `RunPeerService` (`farmserve/peerservice.go`) and `Discovery.Run` (`discovery.go:156`) start with an empty `links` map and never clear `Linked`. A stale `Linked: true` stays until the service meets that peer again, and with the peer off that can be indefinitely.
- D1, meeting record, peer changing `Mail` while a link is up: survives. `Mail` is `d.Mail != nil` and fixed for the process's life, and a restart ends the link.
- D1, readers `linkCarriedMachines` (`slackengine/bridgeout.go:71`) and `peercli/join.go:50`: survive. `join` reads only `Approves`.
- D1, post path `verbs.go:176` → `postMachine`, and reply path `reply.go:40` → `replyAcrossMachinesLocked`: survive. The receiving machine is available on both (`address.Machine`, `original.SendingMachine`).
- D1, sending carrier `PeerMail.Outbound` (`creelcli/peermail.go:60`): survives. It reaches the sender's own live daemon and filters on the same `ReceivingMachine` the gate would read.
- D1/fallback, relay `send` → `sendOne` on a machine with Slack and the button off (`bridgeout.go:160,248`): survives. It leaves the message to the link for two minutes, then reports `button-off` without a notice, and a later link settle still marks it delivered (`machinemail.go:187-215`).
- D1/fallback, relay `peer-unapproved` hold: survives. It is reached only with the button on and Slack set up, where `SendReady` passes on either route, so this is not new.
- D2, `SendReady` refusal texts: survives. `RelayPostReady` has its own texts and is untouched.
- D3, shared reader with peer dirs from `netstate.PeerDirs` (relay `bridgeout.go:65`): survives. Gate and relay run as the same user's processes.
- D4, `machineHoldWayForward`, case where the receiving machine's hub daemon is down or no live hub there has that shortname: **breaks**. `PeerMail.Deliver` returns an error (`peermail.go:132-160`), so no answer is sent, the letter is re-offered, and it returns `bridge-unsettled`. With the link up, the D4 text "check with `lym peer list` that the link … is up" gives no step.
- D4, `lym peer list` as the check: **breaks**. `runList` (`internal/peercli/list.go:35-60`) never reads the meeting record. Its `link` field is always "approved here" or "revoked…", so it cannot show whether a link is up.
- D5, other existing readers of the old rule: **breaks**. The post help text at `internal/creelcli/cli.go:374-375` says "only an orch with its slack button on posts to one". The comments at `creelengine/server.go:55` and `pool.go:75` say "without the Slack bridge". None is in D5's list.

**Findings**

1. MEDIUM, design. Location: `_lym/discussion/decision-record.md`, D4.
   - D4's way forward sends the operator to `lym peer list` to check the link is up, but that verb never reads the meeting record or any open-link state.
   - The way forward rests on a tool fact nobody checked, and the fact is false.
   - Evidence: `internal/peercli/list.go:35-60`. Peers are listed from `peerengine.ReadRecord` with `"link": "approved here"`, there is no `ReadMeetings` call, and the only meeting reader in `peercli` is `join.go:50`.

2. MEDIUM, design. Location: `_lym/discussion/decision-record.md`, D4.
   - A link-route message to a machine whose hub daemon is down, or which has no live hub of that shortname, comes back `bridge-unsettled` while the link is up.
   - D4's added text (check the link is up) and the existing Slack text both point away from the cause, so a machine without Slack gets no step it can take.
   - Evidence: `internal/creelcli/peermail.go:126-160`. `Deliver` returns an error for a daemon not reached or a shortname no live hub reads, so no answer is sent and the letter is offered again.
   - Evidence: `internal/creelengine/machinemail.go:262-263`.

3. MEDIUM, design. Location: `_lym/discussion/decision-record.md`, Open risks and the D1 bound.
   - A meeting record left `Linked: true` by a peer service that died is never cleared at restart.
   - It is rewritten only when the same peer is met again, so with the peer machine off the gate opens indefinitely.
   - Every post passes and returns an hour later where it used to be refused at once. "The bound is that hour" bounds each message, not how long the record stays wrong, and the record states no freshness bound.
   - Evidence: `lymnet/peerservice/link.go:153-191` and `221-234`, the only writers.
   - Evidence: `lymnet/peerservice/discovery.go:156-190` and `lymnet/farmserve/peerservice.go` `RunPeerService`, neither of which resets meetings at start.

4. LOW, consistency. Location: `_lym/discussion/decision-record.md`, D5 and Scope.
   - Places that state the old rule are missing from D5's closed list.
   - The `lym creel post` help says "only an orch with its slack button on posts to one", which the link route makes false.
   - Two daemon comments also tie machine mail to "the Slack bridge".
   - Evidence: `internal/creelcli/cli.go:374-375`, `internal/creelengine/server.go:55`, `internal/creelengine/pool.go:75`.

**Tool calls**

1. grep for "slack button" and "Slack bridge" wording across the creelcli and peercli docs, creelengine and overview: to find readers of the old rule beyond D5's list.
2. grep of the meeting and Linked readers in peercli: to check whether `lym peer list` shows link state.
3. Read of `peercli/list.go` lines 1-26 and 60-130: list output fields.
4. Read of `peercli/list.go` lines 27-60: the peers' `link` field value.

No throwaway repositories created.
