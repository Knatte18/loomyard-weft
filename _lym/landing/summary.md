# Send Slack only knock-offs and replies, and tie thread answers to them

At autonomy `halts` and `full`, Slack now carries only what asks the operator to act:
knock-offs (`[operator] knock-off`, `held`, `split ready`, `merge ready`, and the legacy `severe halt`), the dobby's reminder lines, and the orch's answers to the operator's own Slack messages.
An operator's thread reply under a knock-off or a reminder line reaches the orch with that line quoted, so the answer is tied to its item, and the dobby now reminds of every knock-off, the orch's included, until the event that settles it.

## What changes

- **One knock-off header parser.**
  `creelengine.ParseKnockOffHeader` reads `[operator] <kind> <slug>[ <key>]` from a creel body or from a post as Slack holds it.
  On a Slack post it first drops a leading user mention and undoes Slack's escapes.
  Creel's Slack post event (`openingSlug`), the relay's mention check (`slackengine.knockOffHeader`) and the digest's operator waits (`reportengine`) all call it now.
  The digest now counts a legacy `severe halt` post as a knock-off wait.
- **Reply mark.**
  `creelengine.PostTags` gains `TurnReply`, carried through the request, the journal record and `Message`.
  Only the Go client sets it, and `lym creel post` cannot.
  `PostTags` moves from `verbs.go` to `protocol.go`.
- **Turn-end hook (`internal/slackcli/hook.go`).**
  Every turn end records its time in `turn-ends/<strand>.json` beside the relay's outbox file.
  At `halts`/`full` the hook posts the turn's final text only when creel's log holds a `read`, by the orch strand, of mail from `<shortname>:SLACK`.
  That mail must open with no `slackengine.RelayNoticePrefix` (`[slack relay]`, now exported), and the read must come at or after the last recorded turn end.
  A turn that opens with `[operator]` no longer posts for that reason alone, and a hook with no turn end recorded posts nothing.
  Every post the hook makes carries `TurnReply`.
  `off` is unchanged.
- **Relay enforcement (`internal/slackengine/outbound.go`).**
  At an orch's `halts`/`full`, the relay posts an orch strand's message only when it opens with a knock-off header or carries `TurnReply`.
  It refuses any other such message unposted and mails the sender a `[slack relay]` notice.
  The notice names the rule and the way forward: open it as a knock-off, or say it in the pane.
  Hub programs' mail passes as before.
  The level comes from a new `Hub.OrchAutonomous` seam, wired through `stopclass.Decide(ActionSlackOperatorOnly, …)` as the hook reads it.
- **Thread replies (`internal/slackengine/inbound.go`, `knockoffthread.go`).**
  `readThread` keeps the thread's first message as its parent.
  When the parent opens with a knock-off header (mention dropped, unescaped), or is a reminder line, each forwarded reply opens with `> in reply to: <that line>`.
  The reminder lines now have one formatter pair, `FormatKnockOffReminder` and `FormatWaitReminder`, and one parser, `ParseReminderLine`.
  `scanThreads` also reads threads older than `threadRetention` whose parent names a knock-off in the new `Hub.OpenKnockOffs` set, until that knock-off ends.
- **Dobby (`internal/dobbyengine/operatorposts.go`, `waitreminder.go`).**
  Each wait check scans creel's log for posts to `<shortname>:SLACK` since `State.RelayScanAt`, through the new `WaitReminderDeps.RelayPosts` seam.
  The wiring leaves out every dobby's own posts.
  It records each knock-off header about a listed run once, in `RunState.OperatorPosts`, keyed by kind, slug and key.
  A `held` post ends once no pause covers its run.
  Any other ends once the run stands at another stop or row visit than the one first read after the post.
  A run no longer listed ends its posts.
  These posts are reminded of exactly as the dobby's own knock-off posts, e.g. `fix-login: held open for 30 minutes`.
  `dobbyengine.OpenKnockOffs` lists a state record's open knock-offs, and the relay reads it from the prime's and each beam's record.
- **Text.**
  The `slack-operator-only` row now reads "post to Slack only knock-offs, their reminders and the orch's replies to the operator's own Slack messages".
  The orch role's "Reaching Slack" section drops "open that turn's reply with it" and keeps the `lym creel post` of each knock-off.
  The role and the autonomy stencils say that the relay refuses anything else and that a knock-off at `full` holds only its item and waits with no time-out.
  `role-slack.md` says how a quoted thread reply reads.

## Design decisions

- **End events.**
  The record names no exact end event for `split ready`, `merge ready` and a keyless knock-off.
  The dobby takes "the run stands at another stop or row visit" (child stop/row and history length, or batten's own when there is no child) as the one rule for every kind but `held`.
  The step those posts wait on moves the run on.
  `held` ends with the hold, since a hold is a pause.
- **First scan reads from now on.**
  A post seen late would record the run's current place, which can already be past the step it waited on, and it would then never end.
  So the first scan only sets the scan time.
  Later scans read from the recorded time, and a repeat of a recorded header is dropped.
  The scan time is written whenever posts were read or changed, at least hourly.
- **Failure readings stay open.**
  An unreadable autonomy level posts the orch's message, as the row reads an unread level as `off`.
  An unreadable open-knock-off set falls back to the 24-hour scan.
  A failed log read in the hook records no turn end, so the next turn end reads the same mail.
- **Parent quote.**
  The forwarded reply quotes the parent's whole first line (mention dropped, unescaped), the line the operator saw, and nothing else.
- **Area hubs.**
  The relay reads each dobby state record under an area hub with no symbolic link followed, as it reads the other hub files there.
- **File-length ratchet.**
  `slackProgramPost` moves to `beamcli/dobbycreel.go` beside the new `slackProgramPosts`.
  With `PostTags` moved, `creelengine/verbs.go` and `beamcli/dobbydeps.go` shrink, and their ratchet entries drop to 1398 and 1307.

## Tests

- `slackcli`: `TestReplyHookUnderAutonomyPostsOnlyAnAnswerToTheOperator` runs four turns at `full` over one journal.
  It expects the reply of a turn that read operator mail mid-turn to be posted, marked.
  It expects nothing from the next turn, started by other mail and opening with `[operator]`, and nothing from a turn that read only a `[slack relay]` notice.
  The existing hook rows now expect the mark.
- `slackengine`: the outbound read at `full` refuses an orch status line with the notice.
  It posts an orch's `held` line, a marked reply and a dobby reminder line.
  The inbound read quotes the parent of a `held` post, of a mention-opened knock-off, of a knock-off reminder and of a wait reminder.
  It reads a 30-hour-old thread of an open knock-off and skips that of an ended one.
  `TestReminderLine` pins the line formats.
- `creelengine`: `TestParseKnockOffHeader` replaces `TestOpeningSlug` and covers kinds, keys, mention and escapes.
- `dobbyengine`: an orch's `held` line is reminded of while the hold stands and stops when it lifts.
  A keyless knock-off stops when the run leaves its stop.
  A post about an unlisted run is not recorded, and neither is a status line.

## Merge danger

**Door:** one-way
**Blast radius:** slack

The creel journal and protocol gain `turn_reply`, and the dobby state record gains `operator_posts` and `relay_scan_at`.
Older binaries ignore those keys, but a revert leaves them and the turn-end files in place.
If the hook's pending-answer read or the relay's refusal is wrong, at `halts`/`full` the operator stops getting answers or knock-offs on Slack.
The pane still shows every reply.
