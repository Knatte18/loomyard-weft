```yaml
lens: code-correctness
outcome: reported
```

**code-correctness lens: what I traced, case by case**

- `creelengine.ParseKnockOffHeader`: tried `[operator] held : fix-login`, a body with only a kind phrase, `[operator] knock-offs x`, a body led by a mention, an escaped body, and a held line with words after the slug. Correct.
- `openingSlug`, `slackengine.knockOffHeader` and `reportengine.operatorWait`: each now calls the parser. Tried a keyless knock-off, a legacy knock-off, and a held line, which `knockOffHeader` must reject. Correct.
- `GoClient.PostTagged`/`Ask`, `server.go` VerbPost, `storePost`, `applyPosted`/`applyCarried`/`carryRecords`: traced the `TurnReply` tag through post, fold and carry. Correct. `lym creel post` (`creelcli/cli.go:435`) never sets the tag.
- `LogEntry.RecordsPost`/`RecordsRead`: correct. `Store.Log` filters by `From`/`To`/`Since` inclusively and reads the whole log for any client (`log.go`, `server.go:475`).
- `slackcli.endTurn`: tried a strand that is not an orch, no record yet, a failed read, a failed log query and a failed write. Each case behaves as its doc comment says when the files are reachable. On an area hub they are not: finding F1.
- `slackcli.answerPending`: tried a relay notice that was read, a read of mail from another sender, and an operator read at exactly the `Since` time. Correct. Mail from other machines arrives `From` the remote sender (`bridgein.go:349`), so it is never mistaken for an operator answer.
- `replyHook` ordering at `off`, with a slack presence and no answer pending: it posts, marked. But an `endTurn` failure now ends the hook before any of its checks: part of F1.
- `outbound.orchPostRefused`: tried a status line from an orch, a marked reply, a held line, a hub program's line, a nil seam and a failed seam read. Correct.
- `outbound.noticeRefusedPost`: tried a failed notice post. The failure is logged and the message stays handled. Correct.
- `inbound.scanThreads`: tried an empty open set, a 30-hour-old open knock-off, and an ended one. Pruned thread cursors fall back to `ThreadFloor` (`channelmap.go:105-120`), so a reply is never forwarded twice. Correct.
- `inbound.readThread`/`handle`/`forward`: tried a parent that opens with a mention, a reminder parent, a parent that is neither, and a `thread_broadcast` reply. Correct.
- `threadParentLine`, `namesOpenKnockOff`, `sameKnockOffKind` and `earliestPosted` (empty and legacy cases): correct.
- `FormatKnockOffReminder`/`ParseReminderLine`: tried a keyless line. The optional key group backtracks past ` open`, so the line parses with no key. Correct.
- `dobbyengine.trackOperatorPosts`:
  - First scan (zero `RelayScanAt`): sets the scan time and saves. Correct.
  - Failed `RelayPosts`: keeps the record and the old scan time. Correct.
  - A post re-read in a later window: removed as a duplicate while it stands. Correct.
  - Run no longer listed: the post ends, since `d.runs` is refreshed in `drivePasses` before `waitReminders` (`loop.go:900-912`, `passes.go:265`). Correct.
  - Per-post failures: the episode log flaps between Fail and Recover. Finding F2.
- `addOperatorPost`: tried an unlisted run, a status line, a legacy knock-off and a repeated header. Correct.
- `operatorPostEnded`/`runPlace`: tried a post with no place recorded, a place change, a held post with and without a pause, and a failed read. Correct. Taking the address of the loop copy is safe, because that same copy is appended.
- `saveOperatorPosts`: tried a slug dropped because its run is no longer listed. The slug's entry is rewritten with `OperatorPosts` nil. Correct.
- `openKnockOffs`/`postReminderKey`/`remindOfKnockOffs`: if the orch repeats one of the dobby's own keyed knock-offs, the reminder key is shared, so the line posts once per interval. Correct.
- `beamcli.slackProgramPosts`: tried a beam dobby sender, read events and carried events. Each is left out. Correct.
- `slackcli.orchAutonomous`, `openKnockOffs`, `dobbyState`: tried the prime orch, a beam orch, a missing area record and one unreadable record (the whole set fails and falls back to 24 hours, as documented). Correct.
- `slackengine.TurnEndPath`/`ReadTurnEnd`/`WriteTurnEnd`: tried a missing file and a zero time. Correct on a hub that is not an area hub.

**Findings**

F1 — BLOCKING, design
- Location: `internal/slackcli/hook.go`, `replyHook`/`endTurn`; `internal/slackengine/turnend.go` `TurnEndPath`.
- Summary: on an area hub, the turn-end file sits in a directory the orch's tent cannot read or write. Every orch turn-end hook then fails before it posts, at `off` too, so Slack replies stop entirely on area hubs.
- How it fails:
  - `TurnEndPath` joins `filepath.Dir(geom.OutboxPath)`, which is `relayDir`.
  - On an area hub, `relayDir` is `&lt;user state&gt;/area/&lt;key&gt;/relay` (`internal/hubgeom/slackgeom.go:136,152`).
  - The area's ruleset grants only `geom.SlackDir`, read-only, and grants nothing for the relay directory (`internal/areaengine/ruleset.go:54-63`; `internal/areacli/geometry.go:235`).
  - `ReadTurnEnd` (via `state.ReadJSON` and its lock) and `WriteTurnEnd` therefore fail inside the tent.
  - `endTurn` returns that error, and `replyHook` returns it before its empty-reply, presence, button and level checks (`hook.go:174-178`).
  - Before this change, the hook touched no relay-directory file, so a post at `off` never depended on it.

F2 — LOW, design
- Location: `internal/dobbyengine/operatorposts.go`, `trackOperatorPosts` loop at the `slug+"|operator-post"` episode.
- Summary: `Fail` and `Recover` run once per post under one per-slug episode key. A run with a held post whose pause reads fine and another post whose `ReadChild` fails flips the episode on every check. That logs a failure and a recovery each time, against the "logged once per episode" contract in the function's doc.

Tool calls:
1. `internal/creelengine/log.go` filter and `server.go` VerbLog: to confirm `Since` is inclusive and that a program client may read every log entry. My context lacked the filter body.
2. `internal/slackengine/channelmap.go` `ThreadStart`/`PruneThreads`: to check whether old threads read again would forward replies a second time. Not in context.
3. `internal/dobbyengine` grep for `d.runs` and the `waitReminders` call: to check how fresh the run list is when posts end because their run is no longer listed. Not in context.
4. `passes.go:245-268`, `loop.go:895-916`, `adoptLegacyKnockOffs`: the same check, plus how the state reader adopts legacy records.
5. `bridgein.go` delivery grep: to check that mail from other machines does not arrive `From` `&lt;shortname&gt;:SLACK`, which would make it count as an operator answer.
6. None further. I created no throwaway repository.
