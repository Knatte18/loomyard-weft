## Goal

Send Slack only knock-offs, their reminders and replies to the operator's messages, and tie a thread answer to its knock-off

Takes: The record's D4, D5 and D6 whole. Of D5 it builds every step, the `slack-operator-only` row's new text in `internal/stopclass/actions.go` included; that row's enforcement field and every other table change are the later part `autonomy-cells-overrides`'s. Of D10 it builds the one step D5 rests on: the "Reaching Slack" section of `contracts/orchrole/orch-role.md` drops "open that turn's reply with it" and keeps the `lym creel post`, so the role never asks for a marker the hook no longer reads. The hook and the relay read the level the way `internal/slackcli/wiring.go:155` reads it today, through `stopclass.Decide` with the level alone; the later part moves that call to the resolved cell. The reply mark is a creel message field set only through the Go client's post tags (`creelengine.PostTags`), never by `lym creel post`. The relay reads the open knock-off set from the dobby's record through a seam its wiring injects, since `internal/dobbyengine` imports `internal/slackengine`.
Delivers: At `halts` and `full` the turn-end hook posts a turn's final text only when creel's log holds a `read` event by the orch strand of a `<shortname>:SLACK` message whose subject does not open with the relay notice prefix since the last recorded turn end, marked as the hook's reply; the relay refuses an orch strand's post that is neither a knock-off nor a marked reply, with a `[slack relay]` notice naming the way forward. A thread reply under a knock-off or a dobby reminder line reaches the orch with that header or line quoted first, and the threads of open knock-offs are read past `threadRetention` until their end event. The dobby records and reminds of every knock-off posted to `<shortname>:SLACK`, keyed by its header and ended at the event that settles it. The orch role and autonomy stencils say a knock-off at `full` holds only its item and waits with no time-out, and that the orch posts to the relay only knock-offs.
Exports: The exported knock-off header parser in `internal/creelengine`: production callers `creelengine.openingSlug`, `slackengine.knockOffHeader`, the digest in `internal/reportengine` and the dobby's creel-log scan, all in this part. `slackengine.RelayNoticePrefix`: production caller the turn-end hook in `internal/slackcli`, this part. The reminder-line formatter and parser in `internal/slackengine`: production callers `internal/dobbyengine/waitreminder.go` and `readThread`, this part. The reply-mark message field: set by the `internal/slackcli` turn-end hook and read by the relay in `internal/slackengine/outbound.go`, this part. The open-knock-off seam: read by `scanThreads`, wired from the dobby's record in this part.

## Scope

The part changes these packages:

- internal/creelengine (about 160 changed lines)
- internal/slackengine (about 500 changed lines)
- internal/slackcli (about 280 changed lines)
- internal/dobbyengine (about 280 changed lines)
- internal/reportengine (about 60 changed lines)
- internal/stopclass (about 5 changed lines)
- contracts/orchrole (about 30 changed lines)
- contracts/stencils/autonomy (about 15 changed lines)
- docs (about 50 changed lines)

## Decisions

### D4 — At `full` an item waiting on the operator holds only itself

A knock-off at `full` waits for the operator's answer with no time-out.
It holds only what it concerns:

- A run's halt or held round holds that run: the run is halted already, or `held-round-hold` holds it.
- A board step left to the operator, such as an end of review, holds that entry's step.

Every other run, entry and item goes on.
While the presence is slack, the dobby reminds under slack.remind_after_min, as it does today, until the item's end event, of two kinds of item:

- A knock-off post it made itself.
  That is a halt stamped `settle: operator` (`internal/dobbyengine/knockoff.go:400-404`),
  or at `full` a stall that is not slowness alone, once its chase has stood beam.halt_chase_min (`knockoff.go:659-670`).
  Such a stall includes a halt stamped `settle: orch` (`knockoff.go:522-528`),
  and an unstamped halt while no driver or arbiter is live to settle it (`internal/dobbyengine/stopstall.go:102-117`).
  A stall's post gets no reminder while a pause record covers the run, since `holdKnockOffs` marks its stall held and `openPosts` drops it (`knockoff.go:443-487`).
  A `settle: operator` halt's post keeps its reminders while the run is paused, as `openPosts` keeps it while the run stands at that halt.
- A wait at a row the wiring lists, PR-Review or Sampler-Session (`internal/beamcli/dobbydeps.go:904`).

The dobby also records, and reminds of, every other knock-off posted to `<shortname>:SLACK`:
the orch's own knock-offs, and every `held`, `split ready` or `merge ready` line, whoever posted it (operator review, 2026-12-11).
It finds them in creel's log as posts to the relay's program whose text the header parser of D6 reads as a knock-off,
and keys each by its header: the kind, the slug and, for a halt, the key.
Each kind ends at the event that settles it: the run leaving the halt or the held round,
or the step the header names taken on its entry, such as the raddle parts released or the merge done.
The plan writer maps each kind to its end event; a kind with no end event lym can see is refused as a knock-off kind.
A knock-off the dobby already posted itself is recorded once.
Its reminder lines open with no knock-off opener and reach Slack as they do today, since the relay's filter holds only orch strands (D5).
A thread reply under a reminder line reaches the orch with that line quoted (D6).
With the presence at terminal the item still waits, and the operator at the machine sees it in the pane.

Rationale: the operator decided that a waiting item waits however long it takes while everything else goes on.
The hold machinery exists, and so does the reminder of the knock-offs and waits the dobby reminds of, so the decision confirms them and adds no time-out.

### D5 — Slack gets only knock-offs, their reminders and direct replies

At a level where the `slack-operator-only` row reads `lym`, `halts` and `full`, lym and the orch send the channel two kinds:

- **Knock-off**: a post to `<shortname>:SLACK` whose text opens with one of the knock-off openers in `internal/creelengine/slackpost.go`:
  `[operator] knock-off`, `[operator] held`, `[operator] split ready` or `[operator] merge ready`.
  The legacy `[operator] severe halt` (`creelengine.LegacyKnockOffPhrase`) still reads as a knock-off, as a sender on an earlier build or role text writes it.
  The dobby posts them, and so does the orch with `lym creel post`.
- **Reply**: the final text of an orch turn that ends with an operator answer pending.
  An answer is pending when creel's journal holds a `read` event, by the orch strand, of a message from `<shortname>:SLACK`
  whose subject does not open with the relay's notice prefix `[slack relay]`, after the last turn end the hook recorded.
  The relay mails its own `[slack relay]` notices to orch strands from that same program mailbox, such as `internal/slackengine/outbound.go:413`.
  Every mail the relay posts there opens with the prefix, but the operator's forwarded text, which carries none (`inbound.go:767-777`).
  The prefix is `relayNoticePrefix`, unexported in `internal/slackengine/inbound.go`;
  slackengine exports it as `slackengine.RelayNoticePrefix` (new) for `internal/slackcli` to read.
  Every delivery path journals the read through `journalReadLocked` (`internal/creelengine/verbs.go:807-815`):
  typed into an idle pane, at `markNoticeRead` (`internal/creelengine/deliver.go:821-833`);
  handed over by creel's claim at a tool boundary or at a Stop, or read by id through a reminder, at a reading's `Ack` (`internal/creelengine/verbs.go:854`).
  The hook sends the Stop claim at `internal/creelcli/hookread.go:155`.
  The turn-end hook in `internal/slackcli/hook.go` is a separate short-lived process.
  It queries creel's log for those events, as its prompt hook already queries the log (`internal/slackcli/hook.go:143`).
  `creelengine.LogFilter` holds ID, From, To and Since and no event field (`internal/creelengine/log.go:69-74`).
  A read event's log entry takes From from the message's sender, To from its holder and Subject from its first line (`internal/creelengine/fold.go` `logEntryFor`).
  So the hook queries `LogFilter{From: <shortname>:SLACK, To: <orch strand>, Since: <last turn end>}`
  and keeps the entries whose Event is `read` and whose Subject does not open with the prefix.
  It records each turn end's time in a file per orch strand in the Slack relay's state directory, beside its outbox file, and reads it at the next turn end.
  It posts the final text of a turn that ends with an answer pending.
  Every turn end records its time, whether or not it posted.
  The Slack turn hook runs before creel's Stop delivery inside the merged Stop command (`creelStopHookCommand` in `internal/shuttleengine/claudeengine/settings.go`).
  So mail handed over at a Stop is journaled after the recorded turn end, and the end of the turn that mail continues posts the answer.

The turn-end hook no longer posts a reply because it opens with `slackengine.OperatorMarker`:
at `halts` and `full` a turn with no answer pending posts nothing, whatever it opens with.
A hook that finds no recorded turn end reads the current time as the last one, so its first turn end posts nothing.
The row's text becomes "post to Slack only knock-offs, their reminders and the orch's replies to the operator's own Slack messages".
At `off` the hook still posts every reply while the presence is slack.

The relay enforces the narrowing for orch strands (operator review, 2026-12-11).
At `halts` and `full` it posts a message from an orch strand only when its text opens with a knock-off opener,
or when the message carries the turn-end hook's reply mark.
The hook sets that mark on the creel message it posts, as a field of the message, never as text in it;
an orch's own `lym creel post` cannot set it.
The relay refuses any other message from an orch strand and mails the sender a `[slack relay]` notice naming the rule and the way forward:
open it as a knock-off, or say it in the pane.
Messages from hub programs, such as the dobby's, pass as today.
Under the rule:

- the turn-end hook posts only a reply as above, marked;
- the dobby posts knock-offs and its wait and knock-off reminder lines (`internal/dobbyengine/waitreminder.go:222,247`), which open with no opener and still post, since each concerns an item that waits on the operator;
- the orch posts to the relay only knock-offs, and the relay refuses anything else it posts.

The relay's own `[slack relay]` notices go to the orch, not the operator, and its `[lym-bridge]` posts carry orch-to-orch mail between machines.
Both are relay plumbing outside this rule and stay as they are.

Bound: a reply reaches Slack only from a turn that ends after a forwarded operator message was delivered and before the next turn end.
It follows only such a message, never a relay notice.
It posts that turn's final text once, which can hold status the turn also handled.
The orch role says to end such a turn with the answer.
Claude Code's hooks reference states that the Stop hook does not run when the user interrupts the turn.
So a turn the operator interrupts fires no turn-end hook and posts nothing;
its pending answer carries over, and the next turn's final text posts in its place.
A knock-off reaches Slack only as an explicit post to the relay's program.
From an orch strand at `halts` and `full`, only a knock-off or a marked reply reaches the channel; a hub program's posts are bounded by its code, as today.

Rationale: the operator decided Slack carries only what needs them.
Under the marker rule the orch's whole reply went to Slack whenever it opened with `[operator]`.
The orch's role already posts each knock-off to the relay with `lym creel post`, so posting the marked reply as well sent the ask twice.
Keying the reply on creel's delivery covers an operator message that arrives mid-turn, which a prompt mark misses.
The operator saw `[operator]` posts carry far more than asks, so role text alone does not hold the orch to knock-offs.
The reply mark lets the relay tell a reply from a status line, though both come from the orch strand.

### D6 — Telling a knock-off from a reply, and an answer reaching its item

A knock-off post opens with its header, `[operator] <kind> <slug>` and for a halt its key, as today.
A reply carries no header.
An operator answer reaches the waiting item through the orch:

- A thread reply under a post that opens with a knock-off opener is forwarded with the parent post's header line quoted first, marked as the post it answers.
  The forwarding lives in `internal/slackengine/inbound.go`.
  `Replies` returns the thread's parent as its first message (`internal/slackengine/inbound.go:89-91`).
  `readThread` skips it today (`inbound.go:632`), and `handle` would drop it as a bot's message (`inbound.go:682`).
  `readThread` keeps that first message as the parent of the thread's replies and reads the header from it.
- `scanThreads` reads only the threads whose parent was posted within `threadRetention`, 24 hours
  (`internal/slackengine/inbound.go:590-600`, `internal/slackengine/channelmap.go:13`), and a knock-off can wait longer (D4).
  So `readThread` also takes as a parent a dobby reminder line (`internal/dobbyengine/waitreminder.go:222,247`):
  `<slug>: knock-off <key> open for N minutes`, or `<slug>: waiting at <row> for N minutes`.
  A thread reply under one is forwarded with that line quoted first, marked as the post it answers.
  The knock-off reminder line names the slug and the knock-off's key, and the wait line names the slug and the row the run waits at.
  The two lines' format moves into one exported formatter and parser in `internal/slackengine`, which `waitreminder.go` formats through;
  `internal/dobbyengine` already imports slackengine (`internal/dobbyengine/knockoff.go:29`).
- `scanThreads` also keeps reading, past `threadRetention`, the thread of every knock-off the dobby holds open (D4) and of its reminder lines,
  until the knock-off's end event (operator review, 2026-12-11).
  The relay takes the open set from the dobby's record, so a thread answer to a knock-off is never lost while the knock-off waits, however long.
  A thread whose knock-off has ended falls back to `threadRetention`.
  A top-level message naming the slug always reaches the orch.
- The posted parent carries no sender envelope: the relay posts the sender in Slack's username field (`internal/slackengine/outbound.go:242-253`).
  The envelope `ParseBridgeMessage` reads belongs to bridge messages (`internal/slackengine/bridgein.go:276`).
  The posted text is escaped, and opens with a mention `<@U...> ` when one is due (`outbound.go:211-216`, `internal/slackengine/knockoffmention.go:117`).
  The parser drops a leading Slack mention and reads the unescaped first line.
- The header is read by one exported parser in `internal/creelengine` that returns the kind phrase, the slug and the key, over the four openers and the legacy `severe halt` opener.
  `slackengine.knockOffHeader` and the digest in `internal/reportengine` call it, and `creelengine.openingSlug` becomes a call to it.
- A `thread_broadcast` reply is skipped in the thread read (`inbound.go:635`).
  It reaches the orch through the top-level read without the parent's header, and the orch matches it by the slug it names, as a top-level message.
- A top-level message reaches the orch as today, and the orch matches it by the slug it names.

The orch then settles the item on the operator's word: it resumes, lifts the hold or takes the step.
The item's end event ends the dobby's reminders.

Bound: the relay quotes only the header line of a knock-off parent, or the one line of a reminder parent, and nothing else from it.
The operator's text stays data the orch reads as the operator's word, as inbound mail is today.

Rationale: the header already exists and the dobby already parses it, so a reader tells the kinds apart with no new marker.
A thread reply is the natural Slack answer, and quoting its parent's header ties the answer to the item with no id scheme.

## Constraints

- PATTERN-autonomy-table: the table stays the one answer.
  This design adds overrides that `stopclass` resolves, and the overviews render the resolved table, as `## PATTERN changes` states.
- PATTERN-autonomy-module wins over one line of the entry.
  The entry says the orch's role and stencils render their autonomy lines from the resolved table.
  Rendering resolved cells into the role would make the prompt vary by level and go stale on an override, against that PATTERN.
  D10 meets the entry's purpose, an override reaching the orch, with prose that names rows.
- PATTERN-landing: a pull request's review ends only on the operator's word whatever the autonomy, so `end-review` takes no override (D8).
- PATTERN-config-layers:
  - The override key goes through `configengine`'s layers and is classified in the beam module's `ConfigSpec`.
  - The PATTERN background lists it beside the per-task beam settings, read from beam and prime files only.
  - beam is a per-worktree module, so the run may change its template and code.
  - Setting a hub's own override in its Bolt beam.yaml is the operator's act from the prime, never the run's.
- PATTERN-refusal-way-forward: each new refusal names its way forward (D2, D8).
- PATTERN-sole-parsers: three readers parse the `[operator] <kind> <slug>` opener today:
  `creelengine.openingSlug` (`internal/creelengine/slackpost.go:110-122`), `slackengine.knockOffHeader` (`internal/slackengine/knockoffmention.go:43-61`) and the digest in `internal/reportengine`.
  D6 makes the widened reader one exported parser in `internal/creelengine`, which the other two call.
- Commit 4b3bfd58d already files raddle's tasks released.
  The entry's "the operator still releases raddle's tasks" describes the code before it, so D2 adds no row for it.

## Auto-mode assumptions

- D2's choice of cells that move at `halts`, and the kind each kept row falls under, are mine.
- D3's set of reporting rows is mine.
- D5 applies the narrowing at `halts` and `full` only and keeps `off` as it is, since the `slack-operator-only` row gives nothing at `off`.
- D6 uses the thread and the existing header rather than an answer id.
- The operator reviewed the Sketch on 2026-12-11 and decided three changes:
  the relay refuses an orch strand's post that is neither a knock-off nor the hook's marked reply (D5);
  the dobby records and reminds of every knock-off, the orch's and `held`, `split ready` and `merge ready` included (D4);
  the relay reads the thread of every open knock-off until it ends, past 24 hours (D6).
- D8 takes the override key from the entry's example, joining the row id and the level into one name so `configengine` carries it.
  It reads the key per cell from beam and prime files only, and classifies it Guard.
- D8 allows `held` on `accept-held` at `full` only, where lym's machinery acts on it.
- D11 puts the readable page in `AUTONOMY.md` in Bolt, linked from the README, rather than a README section.

## Open risks

## Acceptance criteria

- D5: one tier0 test of the hooks in `internal/slackcli` at `full` with the presence at slack.
  It expects the reply of a turn that ends after the relay's operator mail was delivered mid-turn to be posted.
  It expects the next turn, started by other mail and opening with `[operator]`, to post nothing.
  It expects a turn that ends after a `[slack relay]` notice was read, with no operator mail read, to post nothing.
- D6: a test in `internal/slackengine`, at the tier of the existing inbound tests, expects a thread reply under an `[operator] held` post to reach the orch with the parent's header line quoted first.
  It expects the same of a parent that opens with a mention of the operator.
  It expects a thread reply under a knock-off reminder line, and one under a wait reminder line, to reach the orch with that line quoted first.
  It expects a thread reply under an open knock-off posted more than `threadRetention` earlier to reach the orch, and one under a knock-off that has ended not to.
- D5: a test in `internal/slackengine`, at the tier of the existing outbound tests, expects the relay at `full` to refuse an orch strand's status line with a `[slack relay]` notice naming the way forward,
  and to post an orch strand's knock-off, a marked hook reply and a dobby reminder line.
- D4: a test in `internal/dobbyengine`, at the tier of the existing knock-off tests, expects an `[operator] held` line the orch posted to be recorded and reminded of while the presence is slack,
  and the reminders to stop at its end event.
- D4: Review: `contracts/orchrole/orch-role.md` and the autonomy stencils say a knock-off at `full` holds only its item and waits with no time-out.
- D5: Review: `contracts/orchrole/orch-role.md` says the orch posts to the relay only knock-offs, and that the relay refuses anything else.
