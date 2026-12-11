---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/slackengine/turnend.go#TurnEndPath
    summary: On an area hub the turn-end file lies in the area relay directory, which the orch's tent can neither read nor write, so every orch turn-end hook fails before it posts and no reply reaches Slack at any level, off included.
    fix: "In internal/slackengine/turnend.go, build TurnEndPath from filepath.Dir(geom.ForwardingPath) instead of filepath.Dir(geom.OutboxPath). ForwardingPath is the hub's Bolt `.lym/slack` directory (internal/hubgeom/slackgeom.go:126,151), which the hook already writes through `lym slack` toggles (internal/slackcli/toggle.go:206) and which an area's HubRoot grant covers (internal/areaengine/ruleset.go:61). Rewrite the comments that say the file sits beside the outbox: TurnEndPath's doc comment, TurnEndsDirName's comment in internal/slackengine/geometry.go, the line in internal/slackcli/doc.go saying each turn end records its time beside the relay's outbox file, and the matching bullet in _lym/landing/summary.md. Unverified: whether shuttleengine's guarded paths refuse an orch session a write grant on the Bolt `.lym/slack` directory; the fixer checks that before relying on it. Also unverified: that a hook test could cover this, since the tier0 harness runs with no Landlock confinement."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/slackengine/knockoffthread.go#postedFirstLine
    summary: leadingMention and postedFirstLine copy the mention drop and Slack unescape that creelengine.ParseKnockOffHeader already does with slackMention and slackTextUnescape, so the two normalisations of a posted header can drift apart.
    fix: "In internal/creelengine/slackpost.go, export the normalisation as one function, for example `SlackPostFirstLine(text string) string`. It drops a leading mention with slackMention, cuts at the first newline, applies slackTextUnescape and trims spaces. ParseKnockOffHeader calls it in place of its own first two lines. In internal/slackengine/knockoffthread.go, delete leadingMention and make postedFirstLine return creelengine.SlackPostFirstLine(text), or call it directly at the two sites in threadParentLine and namesOpenKnockOff."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/operatorposts.go#trackOperatorPosts
    summary: Fail and Recover run once per post under the one per-slug episode key, so a run with one post whose reading fails and another whose reading succeeds logs a failure and a recovery on every check, against the doc comment's once-per-episode contract.
    fix: "In trackOperatorPosts, inside the per-slug loop, keep the first error the posts' operatorPostEnded calls return in a local such as `var readErr error`, and keep every post whose call errs or has not ended. After the inner loop, call d.waitFailures.Fail(slug+\"|operator-post\", ...) once with readErr when it is non-nil, and d.waitFailures.Recover(slug+\"|operator-post\", ...) once otherwise."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: internal/slackengine/knockoffthread_test.go#TestReminderLine
    summary: TestReminderLine is a per-helper test that public-surface tests already cover. TestWaitReminders checks the wait line, knockoff_test.go checks the keyed, keyless and held knock-off lines, and TestInboundRead's thread rows check that both kinds of reminder parse and that another post does not.
    fix: "Delete internal/slackengine/knockoffthread_test.go. Covering tests: TestWaitReminders (internal/dobbyengine/waitreminder_test.go:71) for the wait format. knockoff_test.go:1261 for the keyed knock-off format. TestKnockOffs_AnotherSendersKnockOffIsRemindedOfUntilItsEndEvent (knockoff_test.go:1380,1391) for the held and keyless formats. TestInboundRead's ThreadReplyUnderAKnockOffOrReminderLineReachesTheOrchWithThatLineQuotedFirst and ThreadOlderThanADayIsReadOnlyWhileItsKnockOffStaysOpen rows for parsing. Unverified: that those tests still fail once ParseReminderLine is broken; for the parse side this holds because readThread quotes a parent only when ParseReminderLine accepts it."
---

### [BLOCKING] The turn-end file is unreachable from an area orch's tent

**Location:** `internal/slackengine/turnend.go#TurnEndPath`, reached from `internal/slackcli/hook.go` `replyHook` and `endTurn`.

**Issue:** `TurnEndPath` places the file under `filepath.Dir(geom.OutboxPath)`, the relay directory.
On an area hub that directory is `<user state>/area/<key>/relay` (`internal/hubgeom/slackgeom.go:136,152`).
The area's ruleset grants the area state's `slack` directory read-only and grants nothing on `relay` (`internal/areaengine/ruleset.go:54-63`, `internal/areacli/geometry.go:235`).
The turn-end hook runs inside the orch's tent, so `state.ReadJSON` fails when it takes its read lock, and `WriteTurnEnd` fails too.
`replyHook` calls `endTurn` first and returns its error before the empty-reply, presence, button and level checks (`hook.go:174-178`).
Before this change the hook wrote nothing in the relay directory.
So on an area hub the change stops every orch reply from reaching Slack, at `off` as well, which the board entry keeps posting every reply.
The new file is also state that a confined session must write but is placed where the session cannot reach it, against PATTERN-lym-files' placement rule.
The code-correctness and code-affected-set lenses each raised this, and the handler found it independently; it is kept once.

### [LOW] Header normalisation is duplicated in slackengine

**Location:** `internal/slackengine/knockoffthread.go#postedFirstLine`

**Issue:** `leadingMention` (`knockoffthread.go:47`) is the same pattern as creelengine's `slackMention` (`slackpost.go:175`).
`postedFirstLine` repeats the unescape that `ParseKnockOffHeader` applies, using inbound's `slackUnescape` instead of creelengine's `slackTextUnescape`.
The record's PATTERN-sole-parsers constraint asks for one parser of the header.
This copy of its normalisation is a second definition of how a posted header is read.

### [LOW] Operator-post read failures flap the episode log

**Location:** `internal/dobbyengine/operatorposts.go#trackOperatorPosts`

**Issue:** The inner loop calls `Fail` or `Recover` on `slug+"|operator-post"` once for each post.
Take one run with a held post whose pause reads and a knock-off whose `ReadChild` fails.
Every check then logs a failure followed by a recovery.
The function's doc comment says such a failure is logged once per episode.

### [LOW] TestReminderLine duplicates public-surface coverage

**Location:** `internal/slackengine/knockoffthread_test.go#TestReminderLine`

**Issue:** The test pins the reminder formatters and their parser directly.
The dobby tests already assert each line the formatters render through `remindOfWaits` and `remindOfKnockOffs`.
The inbound thread rows already show that a reminder line is parsed, since only a parsed line gets quoted, and that another post is not.
That makes it a per-helper test the public-surface tests already cover.

## Rejected

- code-scope lens: no findings; its trace of every change to Takes, Delivers and Exports agrees with the handler's reading.
- Handler candidate, an orch repeat of one of the dobby's own keyed knock-offs being recorded twice: rejected. Both entries share one `postReminderKey`, so the reminder posts once per interval, and the doubled entry in the open set only widens the thread scan by the same post.
- Handler candidate, the relay accepting `turn_reply` from any creel client: rejected. The board entry asks only that `lym creel post` cannot set it, and `creelcli/cli.go:435` does not.
