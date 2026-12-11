## Goal

Alert on tenter budgets, budget tented Slack posts, and refuse tented-to-untented creel mail

Takes: D6, D7 and D8 whole, the docs on the split's work as a whole, and both PATTERN changes. D6 follows `watchTenterPolicy` (internal/dobbyengine/tenterpolicy.go): a tenting reader of `network.proxy.events` beside `DeclaredPlaceholders`, wired in beamcli/dobbyprime.go, alerting through `Deps.Notice` and `KnockOffDeps.Slack`. creelengine may not import shuttleengine or reedengine (seam_enforcement_test.go), and orchengine imports creelengine, so the receiver's `RunState.Tented` and `orchengine.State.RunDir` reach creel through a new seam that internal/creelcli/daemon.go wires. The sender's namespace is read beside SO_PEERCRED in peer_linux.go. D8's step that `RevivalWrap` writes `RunState.Tented` in the run record its strand GUID finds is built here, on the lookup tent-account-dir lands. D7's key ships in creelconfig's template.yaml and is named through `configengine.KeyName`; slackcli/hook.go's `replyHook` warns once a day.
Delivers: the dobby's budget alerts with per-destination offsets and the daily host-kind cap; creel's daily Slack byte budget for tented senders; creel's refusal of tented-to-untented mail in the same hub, across hubs at the confirm with the post-back, and across machines by envelope drop; RevivalWrap writing `RunState.Tented`; docs/overview.md's tenting section and rows and docs/slack-app.md's credential directory; PATTERN-tent-exits (new, with pattern/PATTERN-tent-exits.md) and the changed PATTERN-agent-addressing.
Exports: the tenting events-path reader, whose production caller is beamcli's dobby wiring in this part; creelengine's tented-receiver seam, whose production caller is creelcli's daemon wiring in this part; `creel.tented_slack_daily_bytes`, read by creelengine in this part.

## Scope

The part changes these packages:

- internal/creelengine (about 950 changed lines)
- internal/creelconfig (about 30 changed lines)
- internal/creelcli (about 60 changed lines)
- internal/slackcli (about 80 changed lines)
- internal/dobbyengine (about 250 changed lines)
- internal/beamcli (about 80 changed lines)
- internal/tenting (about 60 changed lines)
- internal/shuttleengine (about 30 changed lines)
- docs (about 80 changed lines)
- pattern (about 70 changed lines)

## Decisions

### D6 — The prime dobby sends each tenter budget event to the orch and to Slack

While `shuttle.tenting` is on, the prime dobby reads the events file `_tenter/grants.yaml` names under `network.proxy.events`,
at most once every 10 seconds, from offsets it keeps in its state file beside its tenter policy fingerprint.
For each `budget` event it sends one line to the hub's orch through the dobby's `Notice` seam,
which hands it to the orch as creel mail, as the tenter policy watch does (`internal/dobbyengine/tenterpolicy.go`),
and, while the orch's slack button is on, one line to the hub's Slack program through `dobbyengine.KnockOffDeps`.
The line names the budget, its limit, the amount, the host when the event has one, whether tenter enforced it,
and the event's time.
The host is text the tented program chose, so the line cuts it to 253 bytes, the longest DNS name.
Each destination sends one line for each `session_bytes` and `daily_bytes` event, which name no host.
For `host_bytes` and `new_hosts`, the kinds that name a host, it sends at most one line per kind each UTC day;
it counts later events of that kind in the dobby's log,
and the kind's first line of the next day names how many it counted the day before.

The first read, and a read after the events path changes, start at the file's end.
A file shorter than an offset is read from its start.
A last line without its newline waits for the next read.
Each destination keeps its own offset, advanced only after its send succeeds, so a failed send is retried alone.

Bound: the host is the one program-chosen text the alerts carry outside D7's budget,
at most 253 bytes in one line per host-naming kind a UTC day for each destination, however many hosts the program contacts.

Rationale: tenter's events file is append-only and shared by every start that names it (tenter README, events);
D1 names it for the hub, so a dobby reads its own hub's starts.

### D7 — creel holds a tented strand's posts to Slack to a daily byte budget

creel's daemon counts the body bytes of each post a tented strand sends to `<shortname>:SLACK` or to `<machine>::<name>`,
per hub and UTC day, in a state file outside every tent.
A post that would pass `creel.tented_slack_daily_bytes` (new key, default 1048576) is refused,
naming the key and the way forward: the operator raises it, or the hub waits for the next day.
The orch's turn-end reply hook (`internal/slackcli/hook.go`) warns once a day on that refusal and skips the rest silently.
A post signed as one of lym's programs, or one creel names EXTERNAL, counts as a tented strand's
when its sender is tented as D8 judges such a sender.
Only posts of a program sender outside every tent, such as the dobby's knock-offs and D6's alerts, are not counted;
a knock-off line carries the run's slug, halt key, state, producer and class, never agent text
(`internal/dobbyengine/knockoff.go`).

Tented is judged as in D8.

Bound: a hub's tented strands send Slack at most the key's bytes a day;
a tented orch posting through another tented hub's orch spends that hub's budget,
so the machine's bound is the key times its tented hubs.

Rationale: an orch's text reaches Slack word for word, up to creel's 8 KiB line cap per post, with no limit on the number of posts.

### D8 — creel carries no mail from a tented strand to an untented one

creel refuses a post, or a reply, from a tented strand to an untented one,
in the same hub, another hub of the machine, or another machine.

- A strand sender is tented when its hub has `shuttle.tenting` on,
  or when its process lives in another network namespace than creel's daemon,
  read by the daemon from the peer's pid (`SO_PEERCRED`).
- A sender that signs as one of lym's programs, or that creel names EXTERNAL, is tented when its peer process is:
  it lives in another network namespace than the daemon's,
  or it runs in a strand's pane whose session's last launch was tented.
  A sender in no pane is judged by its namespace alone.
  `resolveSender` (`internal/creelengine/identity.go`) accepts a program claim from an orch's pane
  and from a process in no pane, so the claim alone exempts nothing.
- A sender whose namespace, peer process or pane's launch record cannot be read counts as tented.
- A receiver strand is tented when lym's record of its session's last launch says tented, and untented otherwise.
  The record is `RunState.Tented`, which the revival path through `RevivalWrap` (`internal/shuttleengine/tenter.go`)
  also writes for the session it starts, in the run record found by the revived strand's GUID (D2):
  false when it starts the session without tenter, with the switch off or on the path that warns no tenter is found,
  and true when it wraps the line.
  An orch is judged by the run directory its orch state names (`orchengine.State.RunDir`).
  A receiver whose record cannot be read counts as untented.
- Off Linux, where tenter does not run and creel reads identity from the environment, every sender and receiver is untented.
- A post to one of the hub's own programs is outside the receiver rule; D7 bounds the posts to `<shortname>:SLACK`.
- In the same hub the post is refused at once, naming the receiver and the way forward:
  turn `shuttle.tenting` on in the receiver's hub while it is off, and relaunch the receiver under tenter,
  with tenter on its `PATH`.
- Across hubs the sending daemon stamps the sender's tenting into the post;
  the receiving daemon refuses it at its confirm, journals the refusal as a confirm that answers no,
  and the sending daemon posts the refusal back to the sender from `<shortname>:CREEL`, with the same way forward,
  which the receiving hub's operator or orch carries out.
- Across machines the envelope carries the sender's tenting and the receiving machine drops it and journals the drop;
  the bytes have already reached Slack, within D7's budget.
- Mail from a program or EXTERNAL sender outside every tent is outside the rule.

Bound: in a hub whose tented orch parents an untented worktree, the orch cannot reply to that worktree's agents;
the way forward is the same relaunch.
A program's mail that a verb sends from a tented pane, such as the decision mail `lym loom decision add` sends
as `<shortname>:LOOM`, is a tented sender's, and is refused to an untented run the same way.
creel is the one channel this closes.
Two instruction channels remain:
an untented strand can still read the board and Bolt files a tented agent writes,
which the operator sees on the board;
and a lym program running outside every tent may relay text a tented strand wrote into its own mail.

Rationale: an untented agent can already read every local file,
so the risk is a tented agent instructing an unconfined one to send the code out.
The receiver is judged by its last launch alone, since the switch is the hub's,
and a launch with no tenter on PATH runs unconfined with the switch on.

## Constraints

- The proxy, budgets, trusted routes and token pinning ship in tenter `v0.2.0`, which lym's `go.mod` already requires:
  the proxy commits 873d68d, 1cece66 and 1286c7c and the token-file placeholders 8632b17 are in tag `v0.2.0`
  (`git -C <tenter> tag --contains`, run during Discussion).
  No commit or tag is named `netconfine`: the body's wait on tenter's tag is met by `v0.2.0`.
- Claude Code runs under the `anthropic` route's two endpoints:
  tenter's `claude-code` template carries the same route,
  and tenter's live Claude Code attack test ran under it (tenter a8b808e, c431797).
- tenter sets `HTTPS_PROXY`, and `NO_PROXY` to `127.0.0.1,localhost,::1`, for the program
  (tenter README; tenter's grants package, sections.go), so git and Claude Code reach a route on `127.0.0.1` directly.
- tenter routes a plain-HTTP request by its path's first segment on the proxy port, forwards it over TLS,
  sets the route's credential header from a file read once at start, and refuses any grant reaching that file
  (tenter README, Trusted routes).
- git reads `GIT_CONFIG_COUNT` config from 2.31 (git-config(1), ENVIRONMENT); the hub machine runs git 2.53.0.
  lym's host-side git passes its pins as `-c` flags (`internal/gitexec/confine.go`), so they do not collide.
- The repository config the unconfined pusher reads, and so its push URL, is a path no tent may write:
  the launch check guards each checkout's git program paths (`internal/shuttleengine/tenter.go`).
- tenter's events have the kinds `start`, `connect`, `close`, `request`, `refused`, `budget` and `end`;
  a `budget` event carries `budget`, `limit`, `amount`, `enforced` and, for `host_bytes` and `new_hosts`, `host`
  (tenter's proxy package, events.go and budget.go).
  A start writes one `host_bytes` event per host, and one `new_hosts` event naming the first host past it.
- The Messages API takes a `url` source for an image block (`URLImageSource`) and a document block (`URLPDFSource`),
  and takes image and document blocks inside a `tool_result` block's `content`
  and image blocks inside a document's `content` source
  (Anthropic's Messages API reference, https://platform.claude.com/docs/en/api/messages, read during review).
- tenter's body selector descends into every element of an array at each `[]`, at any depth,
  so `messages[].content[].source.type=url` reaches a content block's source type
  (tenter's proxy package, guard.go, `parseBodySelector` and `matchesElements`).
  A selector stops at a string `content`, which holds no source.
- `PATTERN-lym-files`: D4's credential directory is named only by `lymdirs`, and its lock comes from `lock`.
- `PATTERN-config-key-names`: D7's key is rendered in messages through configengine's key-name helper.
- `PATTERN-config-layers`: D7's key ships in creel's template; the run writes no hub config.

## Auto-mode assumptions

- D1's starting budgets are values for the `lyt` trial to tune, not measured figures.
- D1, D4, D6, D8 and D9 rest on further auto-picks, listed in the support log's question ledger.
- D8's read of a tented peer's `/proc/<pid>/ns/net` is unobserved.
  tenter v0.2.0 clones `CLONE_NEWNET` (tenter `cli/namespace_linux.go`);
  the tier1 D8 test pins the read, and an unreadable namespace counts as tented.

## Open risks

- A `budget` event carries no session name, only tenter's start id, so D6's line cannot name the strand that spent the budget.

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - revival-aborts-on-unreadable-sibling-run-dir (class design, severity MEDIUM, open in rounds 1)
  - slack-budget-spent-before-post-stored (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- A tier0 test of the dobby tick holds D6: an events file with a `budget` line yields one orch line and,
  with the button on, one Slack line; the first read starts at the end; the offsets survive a restart;
  a failed Slack send is retried without a second orch line;
  many distinct hosts in one day send no more than one line per host-naming kind,
  and the next day's first line of a kind names the events counted the day before;
  a second start's `session_bytes` event that day sends its own line;
  a host past 253 bytes is cut.
- A tier0 test in creelengine holds D7: a tented strand's Slack posts are refused once the day's bytes would pass the key,
  and neither a program sender's post from outside every tent nor an untented sender's is counted;
  a program-signed or EXTERNAL post from a tented peer is counted, a row named as guarding the Goal.
- A tier0 test in creelengine holds D8: a tented strand's post to an untented strand is refused in the same hub,
  and across hubs is refused at the confirm with the refusal posted back to the sender;
  a program-signed or EXTERNAL post from a tented peer to an untented strand is refused, a row named as guarding the Goal;
  a sender whose tenting cannot be read is refused, while a program sender in no pane outside every tent is delivered;
  `lym loom decision add`'s mail from a tented pane to an untented run is refused;
  a revived receiver whose revival ran under tenter is tented;
  a receiver revived without tenter after a tented launch is untented;
  a post between two tented strands, from an untented one, or from a tented strand to a hub program, is delivered.
- A tier1 test in creelengine holds that the daemon reads a process started under tenter
  as living in another network namespace (D8).
- Review: `docs/overview.md`'s tenting section links `docs/tenter-network.md` (new),
  the board intake and landing rows state D1's refusals inside a tent,
  the githubclient, creel, dobby and selfreport rows state D4 to D9's behaviour,
  and `docs/slack-app.md` names D4's credential directory.
- Review: `pattern/PATTERN-tent-exits.md` (new) states the entry's rules, D4's old-place window among them,
  and names the tests that hold them.

## PATTERN changes

- `PATTERN-tent-exits` — adds: Reaching outside from a tent: network only via tenter's proxy, routes holding the credentials; no lym credential readable in a tent but one an older lym writes mid-session; Slack posts within creel's daily budget and no mail to an untented strand; no GitHub write from a tent. (test)
- `PATTERN-agent-addressing` — changes: Naming or messaging an agent: names only via `internal/agentname`; only through creel; across hubs with the sender confirmed, across machines orch to orch via the Slack relay; authority only for a trusted hub's or approved machine's orch; never tented to untented. (test)
