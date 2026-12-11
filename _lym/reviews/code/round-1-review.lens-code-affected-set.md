```yaml
lens: code-affected-set
outcome: reported
```

**Lens: code-affected-set.** I traced each change to the code, docs, tests and rules that read or describe it. Every member is covered except two.

**Coverage per change**
- **`slack-operator-only` row text** (`internal/stopclass/actions.go`): covered. Its doc comment, the `docs/overview.md` table row and its rendering are updated, and no other copy of the old text remains in `internal`, `contracts` or `docs`.
- **Hook stops using the `OperatorMarker` rule; `hookActionUnmarked` becomes `no-answer`**: covered.
  - Updated: the hook help text, `slackcli/doc.go`, `docs/overview.md`, `role-slack.md`, and the `orch-role.md` line "open that turn's reply" (removed).
  - No test or doc asserts "unmarked" for this hook.
  - `orch-role.md:221` "never opens with `[operator]`" is about status lines and stays correct.
- **`relayNoticePrefix` becomes `RelayNoticePrefix`**: covered. All slackengine users are renamed and the hook reads the export.
- **`PostTags` moves to `protocol.go` and gains `TurnReply`**:
  - Request, server dispatch, journal record, `Message`, `applyPosted`, `applyCarried`, `carryRecords` and the GoClient's `PostTagged` and `Ask` all carry it.
  - `lym creel post` (`creelcli/cli.go:435`) does not set it, as the record requires.
  - The `autonomyengine` re-posts (`mailbox.go:240`, `wait.go:199`, `module.go:171`) copy the tags field by field and drop `TurnReply`. They forward run posts to the orch, not orch posts to `SLACK`, so nothing reads the mark there.
- **`creelengine.ParseKnockOffHeader`**: covered.
  - It replaces `openingSlug`'s body, `slackengine.knockOffHeader`, the digest's `operatorWait` and the dobby scan.
  - The reportengine import allowlist drops slackengine, and the dobbyengine allowlist adds creelengine.
  - No test or doc depends on the removed `operatorWaits`.
- **Reminder lines (`FormatKnockOffReminder`, `FormatWaitReminder`, `ParseReminderLine`)**: covered. `waitreminder.go` formats through them and no other copy of the format string exists in `internal`. The knock-off reminder now names its kind, which `doc.go` and the summary describe.
- **New state keys `operator_posts` and `relay_scan_at`, and the new journal key `turn_reply`**: covered. They are tolerant records written through `UpdateState` and `state`, and the summary's merge-danger section names them.
- **Relay reads every dobby state record (`slackcli/wiring.go` `openKnockOffs`)**: covered. The relay runs outside the area as the supervisor's child, and the area path is read through `readBeneath`.
- **New turn-end file under the relay dir (`slackengine/turnend.go`, `TurnEndPath`)**: not covered. See finding 1.
- **File-length ratchet**: covered. `dobbydeps.go` is 1307 lines and `verbs.go` 1398, matching the new entries.
- **Stencils and role**: covered.
  - The D4 wording is in `orch-role.md` and the four autonomy stencils.
  - The D5 wording ("posts only knock-offs", "relay refuses anything else") is in `orch-role.md` and `role-slack.md`.
  - No unasked rule is dropped.
- **Commit messages**: no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed.
- **Declared PATTERN changes**: the directive declares none.

**Findings**

1. **BLOCKING, design.** Location: `internal/slackengine/turnend.go:22` (`TurnEndPath`), called from `internal/slackcli/hook.go` `endTurn`.
   - In an area hub the turn-end file sits in the area relay dir, `&lt;user state&gt;/area/&lt;key&gt;/relay/turn-ends/` (`hubgeom/slackgeom.go:136`). The area's grants give no access there: `areaengine/ruleset.go:54` grants only `SlackDir` read-only, and `relay` is outside `HubRoot` and `AreaRoot`.
   - `endTurn` runs first in `replyHook`. Its `ReadTurnEnd`/`WriteTurnEnd` (and the lock file `recordLockPath` puts in a `locks` subdirectory there) fail inside the tent. The hook then returns an error on every turn end, at every level.
   - Result: in an area hub, no orch reply reaches Slack any more, at `off` included.
   - This also breaks PATTERN-lym-files and PATTERN-closed-area: the new file is state the confined session must write but cannot reach.
   - Evidence: `hubgeom/slackgeom.go:126-152`, `areaengine/ruleset.go:54-63`, `areacli/geometry.go:224-236`, `slackcli/hook.go:174-178`.

2. **LOW, consistency.** Location: `internal/slackengine/knockoffthread.go:47,79-82` (`leadingMention`, `postedFirstLine`).
   - These re-implement the mention drop and Slack unescape that `creelengine.ParseKnockOffHeader` already does (`slackMention` and `slackTextUnescape` in `creelengine/slackpost.go:173-178`).
   - D6 and the PATTERN-sole-parsers constraint in the record ask for the Slack form of the header to be read by one exported parser. Now two copies of the normalising regex can drift apart.
   - Evidence: `knockoffthread.go:47`, `creelengine/slackpost.go:175`.

No throwaway repositories created.

Tool calls:
1. Grepped for the old marker-rule wording, `OperatorMarker` users, the `unmarked` action and Slack docs, to find remaining readers of the changed rule. The manifest had no repo-wide search for them.
2. Grepped `orch-role.md` for the old text, read the report replies test and checked the tent PATTERN background, to settle whether the hits from call 1 assert the old rule.
3. Grepped for tests and texts asserting the old wording or the reminder-line format strings, since the manifest held no test search for them.
4. Ran `wc` on the ratchet files and grepped for import allowlists and boundary PATTERNs, to check the ratchet entries and whether slackcli has an allowlist the new import needs.
