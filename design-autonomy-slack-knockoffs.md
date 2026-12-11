# Send Slack only knock-offs, their reminders and replies to the operator's messages, and tie a thread answer to its knock-off

`autonomy-slack-knockoffs` · Task · feature, slack, creel, dobby, report, orch, stencil, docs · starting · Worktree-Create

Decision record: [Sketch](decision-autonomy-slack-knockoffs.md)

Depends on: [`creel-cross-hub-followup-1d10bf`](design-creel-cross-hub-followup-1d10bf.md)

Filed from the Sketch `autonomy-presence-levels`.

Takes: The record's D4, D5 and D6 whole. Of D5 it builds every step, the `slack-operator-only` row's new text in `internal/stopclass/actions.go` included; that row's enforcement field and every other table change are the later part `autonomy-cells-overrides`'s. Of D10 it builds the one step D5 rests on: the "Reaching Slack" section of `contracts/orchrole/orch-role.md` drops "open that turn's reply with it" and keeps the `lym creel post`, so the role never asks for a marker the hook no longer reads. The hook and the relay read the level the way `internal/slackcli/wiring.go:155` reads it today, through `stopclass.Decide` with the level alone; the later part moves that call to the resolved cell. The reply mark is a creel message field set only through the Go client's post tags (`creelengine.PostTags`), never by `lym creel post`. The relay reads the open knock-off set from the dobby's record through a seam its wiring injects, since `internal/dobbyengine` imports `internal/slackengine`.
Delivers: At `halts` and `full` the turn-end hook posts a turn's final text only when creel's log holds a `read` event by the orch strand of a `<shortname>:SLACK` message whose subject does not open with the relay notice prefix since the last recorded turn end, marked as the hook's reply; the relay refuses an orch strand's post that is neither a knock-off nor a marked reply, with a `[slack relay]` notice naming the way forward. A thread reply under a knock-off or a dobby reminder line reaches the orch with that header or line quoted first, and the threads of open knock-offs are read past `threadRetention` until their end event. The dobby records and reminds of every knock-off posted to `<shortname>:SLACK`, keyed by its header and ended at the event that settles it. The orch role and autonomy stencils say a knock-off at `full` holds only its item and waits with no time-out, and that the orch posts to the relay only knock-offs.
Exports: The exported knock-off header parser in `internal/creelengine`: production callers `creelengine.openingSlug`, `slackengine.knockOffHeader`, the digest in `internal/reportengine` and the dobby's creel-log scan, all in this part. `slackengine.RelayNoticePrefix`: production caller the turn-end hook in `internal/slackcli`, this part. The reminder-line formatter and parser in `internal/slackengine`: production callers `internal/dobbyengine/waitreminder.go` and `readThread`, this part. The reply-mark message field: set by the `internal/slackcli` turn-end hook and read by the relay in `internal/slackengine/outbound.go`, this part. The open-knock-off seam: read by `scanThreads`, wired from the dobby's record in this part.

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
