```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the board entry's goal points, and check that every goal point is built.

**Decisions.** The answer key is the decision record alone. Its `## Goal` holds three points: Takes, Delivers and Exports. The record has no `Added after Discussion` entries.

**Per change**
1. One knock-off header parser: `creelengine.ParseKnockOffHeader`, `KnockOffHeader`; `openingSlug`, `slackengine.knockOffHeader` and the digest's `operatorWait` now call it; `TestParseKnockOffHeader`. Traces to Exports (the header parser) and Takes (D6).
   - The digest now counts the legacy `severe halt` post as a knock-off wait. That is forced by D6's parser, which covers the legacy opener.
   - The `reportengine` import allowlist drops `slackengine`. That is forced by the move to the parser.
2. Reply mark: `TurnReply` in `PostTags`, `Request`, `record`, `Message`, the server dispatch, the fold carry and the GoClient `PostTagged`/`Ask`. Traces to Takes ("a creel message field set only through the Go client's post tags") and Exports. `lym creel post` (`creelcli/cli.go:435`) sets no `TurnReply`.
3. Moves forced by the file-length ratchet: `PostTags` from `verbs.go` to `protocol.go`, `slackProgramPost` from `dobbydeps.go` to `dobbycreel.go`, and the lowered entries in `cmd/lym/filelength_test.go`. PATTERN-file-length forces them, since the traced changes add lines to files the ratchet lists.
4. Turn-end hook: `endTurn`, `answerPending`, `turnend.go`, `TurnEndsDirName`, `strandClient.PostTagged`, the `no-answer` action, the hook help text and `slackcli/doc.go`. Traces to Delivers (the hook posts only with an operator read pending, marked) and to Takes (D5).
   - Exporting `RelayNoticePrefix` and renaming its call sites traces to Exports.
   - `LogEntry.RecordsRead` and `RecordsPost` are helpers the hook and the dobby scan need, so they are forced.
5. Relay refusal: `orchPostRefused`, `noticeRefusedPost`, the `Hub.OrchAutonomous` seam and `slackcli.orchAutonomous` through `stopclass.Decide` with the level alone. Traces to Delivers (the relay refuses an orch post that is neither a knock-off nor a marked reply, with a notice) and to Takes (read the level as `wiring.go:155` reads it).
6. Thread quoting: `readThread` keeps the parent, `threadParentLine`, `handle`/`forward` take a parent, plus `knockoffthread.go` with `FormatKnockOffReminder`, `FormatWaitReminder` and `ParseReminderLine`, and `TestReminderLine`. Traces to Delivers (the thread reply quotes the header or reminder line) and to Exports (the reminder-line formatter and parser, called by `waitreminder.go` and `readThread`).
7. Threads read past retention: `scanThreads` with `earliestPosted`, `namesOpenKnockOff`, the `Hub.OpenKnockOffs` seam, `slackcli.openKnockOffs` and `dobbyState`, and `dobbyengine.OpenKnockOffs`. Traces to Delivers (open knock-off threads are read past `threadRetention` until their end event) and to Exports (the open-knock-off seam, wired from the dobby's record).
8. Dobby records every knock-off: `operatorposts.go`, `WaitReminderDeps.RelayPosts`, `slackProgramPosts`, `State.RelayScanAt`, `RunState.OperatorPosts`, the `waitreminder.go` changes, the `dobbyengine` doc, the knock-off test and the import allowlist. Traces to Delivers (the dobby records and reminds of every knock-off posted to SLACK, keyed by header, ended at its settling event) and to Exports (the dobby's creel-log scan calls the parser).
9. Role, stencil and row text: traces to Delivers (a knock-off at `full` holds only its item with no time-out, and the orch posts only knock-offs) and to Takes.
   - In `orch-role.md`: "open that turn's reply with it" is dropped and `lym creel post` is kept, which is Takes' D10 step. The D4 lines and the "post nothing else" line are added.
   - The four autonomy stencils gain the hold and no-time-out lines.
   - The `slack-operator-only` row text changes in `actions.go`, and the enforcement and table cells are unchanged, as Takes asks.
   - Changes forced by the traced behaviour: `role-slack.md`, whose old "open every reply with `[operator]`" contradicts D5; the overview's Slack paragraph and its rendered row; and the slackengine `doc.go` and file headers.
10. Commit 65b27891 (import allowlists): forced by changes 1 and 8.

**Per decision**
- Takes (D4, D5, D6 whole; the row text only; the D10 step; the level read through `stopclass.Decide`; the reply mark through Go post tags only; the injected open set): built by changes 1, 2, 4, 5, 6, 7, 8 and 9.
- Delivers (hook, relay refusal, thread quote, threads past retention, dobby record and reminders, role and stencil wording): built by changes 4, 5, 6, 7, 8 and 9.
- Exports (header parser with its four production callers, `RelayNoticePrefix`, reminder formatter and parser, reply-mark field, open-knock-off seam): built by changes 1, 2, 4, 6, 7 and 8.

**Findings:** none. Every change traces to a goal point or is forced by a traced change, and every goal point has at least one change that builds it.

**Tool calls**
1. Read `contracts/orchrole/role-raddle-split.md` lines 1–20, to learn what slug a `split ready` line names. The manifest had only the grep hit.
2. Grepped `dobbyengine` for raddle and the `d.runs` assignment, to see whether the dobby lists raddle runs, so a `split ready` line has an entry to record. The manifest did not cover it.

I created no throwaway repositories.
