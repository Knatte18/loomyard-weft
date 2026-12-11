# Alert on tenter budgets, cap tented Slack posts, refuse tented mail

Tented sessions could still reach outside through two channels: creel mail to an unconfined session, which could then send code out, and Slack, where an orch's text goes out word for word with no cap on the number of posts.
This change closes the first, bounds the second, and tells the operator when tenter's proxy budgets are hit.

## Tenter budget alerts in the prime's dobby

While `shuttle.tenting` is on, the prime's dobby reads the events file that `_tenter/grants.yaml` names under `network.proxy.events`, at most once every 10 seconds (`internal/dobbyengine/tenterbudget.go`).
Each `budget` event becomes one `[tenter]` line to the orch through `Deps.Notice` and, while the orch's slack button is on, one line to Slack through `KnockOff.Slack`.
The line names the budget, its limit, the amount, the host when the event has one, whether tenter enforced it, and the event's time.
The host is text the tented program chose, so control characters are dropped and it is cut to 253 bytes.

- `session_bytes` and `daily_bytes` events each get their own line.
  `host_bytes` and `new_hosts` get at most one line per kind per UTC day for each destination;
  later events of that kind go to the dobby's log, and the kind's first line the next day names how many were counted.
- `State.TenterBudget` keeps one offset per destination, advanced only past what that destination got,
  so a failed Slack send is retried without a second orch line, and a restarted dobby goes on from the offsets it last recorded.
  The offsets are written once after every send of a read, so a dobby stopped between a send and that write sends those lines again.
- The first read, and a read after the events path changes, start at the file's end.
  A file shorter than an offset is read from its start, and a last line with no newline waits for the next read.
- Slack passes over events while the button is off, so turning it on sends no backlog.

`tenting.EventsPath` reads the events path from the grants file, expanding a leading `~`; `beamcli.hubTenterBudget` wires it and reads the switch at each read.

## creel: no mail from a tented sender to an untented strand

The daemon now judges each sender's tenting in `resolve` and stamps `Sender.Tented` (`internal/creelengine/tenting.go`):

- A sender whose process lives in another network namespace than the daemon is tented.
  The namespace is read from `/proc/<pid>/ns/net` beside `SO_PEERCRED` (`peer_linux.go`).
- A strand sender is also tented while its hub has `shuttle.tenting` on.
- A program-signed or EXTERNAL sender is tented when it runs in a strand's pane whose last launch was tented.
  One in no pane is judged by its namespace alone, so a program claim exempts nothing.
- A namespace, switch or launch record that cannot be read counts the sender as tented.
- A receiver strand is tented when its session's run record says `RunState.Tented`; an orch is judged by the run directory `orchengine.State.RunDir` names.
  A receiver whose record cannot be read counts as untented.
- Off Linux nobody is tented.

A tented sender's mail to an untented strand is refused:

- In one hub, a post, reply, inject or forward is refused at once, naming the relaunch under tenter as the way forward.
  A strand's command into its own session (the remote-control command) passes; mail to one of the hub's programs is outside the rule.
- Across hubs, `HubMail.Tented` carries the sender's tenting and is part of the confirm tuple.
  The receiving daemon journals a drop and answers `tented-receiver`, and the sending daemon posts the refusal back to the sender from `CREEL` with the way forward.
- Across machines, the bridge envelope ends with `tented=1`, and the receiving creel drops the mail and journals the drop.

creelengine cannot import shuttleengine or orchengine, so the receiver's launch record reaches it through the new `creelengine.Tenting` seam, which `internal/creelcli/tenting.go` implements and the daemon wiring sets.

`RevivalWrap` now writes `RunState.Tented` into the revived strand's run record, found by its GUID: true when it wraps the line in tenter, false when the session starts without tenter.
A record that cannot be found is logged at Warn and the revival goes on.
A record that cannot be written fails an untented revival with a way forward, so a stale tented mark never lets tented mail reach an unconfined session; it is only a warning for a tented revival.

## creel: daily Slack byte budget for tented senders

The new key `creel.tented_slack_daily_bytes` (default 1048576, category confinement, shipped in creelconfig's `template.yaml`) bounds the body bytes a hub's tented senders post to `<shortname>:SLACK` or to `<machine>::<name>` per UTC day.
The count lives under the per-user state directory (`lymdirs.CreelSlackBudgetDirName`), outside every tent.
A post that would pass the key is refused, naming the key and the way forward.
Bytes of a post or reply that is refused later or fails to be journaled are given back.
The first refusal of a day matches `ErrTentedSlackBudget` and later ones `ErrTentedSlackBudgetRepeat`, so the orch's reply hook (`slackcli/hook.go`) logs a warning once a day and drops the rest silently.
Posts from a program sender outside every tent, such as the dobby's knock-offs and the budget alerts above, are not counted.

`ReplyWith` and `relayReplyCheck` now share `repliedMessageLocked`, so a reply the sender may not make is refused before anything is counted.

## Docs and patterns

- `docs/overview.md`: the tenting section links `docs/tenter-network.md`, and the dobbyengine, boardcli, selfreportcli, landingshed, githubclient, creelconfig, creelengine and Slack rows state the tent behaviour.
- `docs/slack-app.md` names the credential directory's resolution order and the window in which an older lym's `slack.json` is readable.
- New `PATTERN-tent-exits` (`pattern/PATTERN-tent-exits.md`), and `PATTERN-agent-addressing` gains the rule "never tented to untented".

## Design notes

- A budget event carries tenter's start id, not a session name, so an alert cannot name the strand that spent the budget.
- A hub's tented orch posting through another tented hub's orch spends that hub's budget, so the machine's bound is the key times its tented hubs.
- creel is the one channel this closes: an untented strand can still read board and Bolt files a tented agent writes, and a lym program outside every tent may relay a tented strand's text in its own mail.
- In a hub whose tented orch parents an untented worktree, the orch cannot reply to that worktree's agents until those agents are relaunched under tenter.

## Tests

- `TestAlertTenterBudgets` (`internal/dobbyengine/tenterbudget_test.go`): a `budget` line yields one orch line and, with the button on, one Slack line;
  the first read starts at the end; the offsets survive a restart; a failed Slack send is retried without a second orch line;
  many hosts in a day send one line per host-naming kind, and the next day's line names the count; a second start's `session_bytes` event sends its own line; a long host is cut.
- `TestStore_TentedSlackBudget` (`internal/creelengine/tenting_test.go`): a tented strand's posts are refused once the day's bytes would pass the key;
  neither an untented sender's post nor a program sender's from outside every tent is counted,
  while a program-signed or an EXTERNAL post from a tented peer is counted.
- `TestDaemon_TentedSenderMail`, `TestStore_TentedSenderMail`, `TestDaemon_CrossHubTentedMail` and `TestStore_TentedMachineMail` (same file):
  a tented strand's mail to an untented strand is refused in one hub, and across hubs at the confirm with the refusal posted back;
  a program claim from a tented orch's pane, as `lym loom decision add` sends, and an EXTERNAL sender in a tent are refused to an untented strand;
  a sender whose tenting cannot be read is refused, while a program sender in no pane outside every tent is delivered;
  mail between two tented strands, from an untented one, or from a tented strand to a hub program is delivered; across machines the mail is dropped.
- `TestRevivalLine` (`internal/shuttleengine/tenter_test.go`): a revival wrapped in tenter marks the run record tented;
  one with the switch off, or on with no tenter, marks a tented record untented; a line that starts nothing leaves the record alone.
- `TestPeerProcess_OtherNetNamespace` (`internal/creelengine/peer_netns_linux_test.go`, tier 1): a process in a network namespace of its own reads as another namespace.
- `TestHubTenting_ReadsTheOrchsLaunchRecord` (`internal/creelcli/tenting_test.go`), `TestEventsPath` (`internal/tenting/tenting_test.go`) and new `TestBridgeMessage` rows (`internal/slackengine/bridgemessage_test.go`) cover the seam, the events path and the `tented=1` envelope.

## To check by hand

- The network-namespace read is tested against a process cloned with `CLONE_NEWUSER | CLONE_NEWNET` (`TestPeerProcess_OtherNetNamespace`), not against a real tenter start.
  Post from a session started under tenter to an untented strand and confirm creel refuses it.
- Mixed versions: an older receiving hub confirms without `tented`, so a tented sender's cross-hub mail to it is answered no and dropped.
  An older machine's bridge parser rejects an envelope with `tented=1`.
  Check the behaviour across a hub or machine still on the old binary.
- The Slack budget is counted before the post or reply is journaled and given back on failure (`internal/creelengine/tenting.go` `checkLocalSend`, `refundSlackBudget`; `crossmachine.go` `postMachine`, `replyAcrossMachinesLocked`; `verbs.go` `ReplyWith`).
  Confirm that a refused or failed post, and a reply to SLACK mail the sender does not hold, leave the day's count unchanged.
- A revival with no run record for the strand and an unreadable sibling run directory must not fail (`internal/shuttleengine/tenter.go` `recordRevivalTented`).
  Confirm such a revival, with the switch off, still starts its session.

## Merge danger

**Door:** two-way
**Blast radius:** tenting

A wrong change reaches creel's mail and Slack budget, every strand revival through `RevivalWrap`, the prime's dobby loop and state, and the Slack relay's envelope and the orch's reply hook.
