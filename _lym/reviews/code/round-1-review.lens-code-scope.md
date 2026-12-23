```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing the range `96a7c4847..HEAD` to the board entry's goal points and the one `Added after Discussion` entry. Read-only; no repository created.

## Changes and what they trace to

| Change | Traces to |
|---|---|
| New per-orch away record (`slackengine/away.go`, `Geometry.AwayPath`, `slackgeom.go`), `presence.go` deleted | Goal: away per orch; old presence record dropped, every orch starts present |
| `slack away`/`back` act on the worktree's orch, mail it on a change and need no setup (`cli.go`, `records.go`, `wiring.go` `postNotice`) | Goal: what sets and ends away; one message to that orch alone; no Slack setup |
| `slack toggle away`, `BarLine` empty without an orch | Goal: toggle per orch; a task's session draws none |
| Inbound: an operator's message sets away silently; `lym away`/`back` act per orch with a notice | Goal: what sets and ends away; own text sends no message |
| `lym status` answers for the channel's orch; `slack status` lists `away` | Forced by dropping the presence |
| `slackcli/hook.go` `promptLine`, `HookOutput` prompt case, `discardErrors` in `settings.go`, `spec.go`/`engine.go` docs | Goal: one line per turn; hook output no longer discarded |
| `isLaunchLine`, `skillLoadLead`, `lymLinePrefix` widened to `[lym` | Forced: lines lym types must not end away |
| `replyHook`, `latestUnanswered`, `Answered`, `creelengine` `RecordsRead` | Goal: only the answer to the operator's Slack message goes to Slack |
| `WithPresence`, `Paths.AwayPath`/`CreelName`, `orchcli` launch and restart prompts | Goal: state always stated after start, restart, compact, distill, refresh |
| `EnsureRelayWhileAway` gates on any away orch with its button on, `OutcomePresent` | Goal: what a hub's relay needs |
| `RelayState.Stopped`, `MarkRelayStopped`, `OutcomeStopped`, reworded `slack stop` | Forced, see below |
| `countStartFailures` extracted, give-up path reordered | None (finding 1) |
| `beamcli/orchaway.go`, `waitReminderDeps.Away` | Goal: dobby's reminders read their orch's away state |
| `keeper.go` drops the away state on retire | Forced by the per-orch record |
| Toggle order, single `auto` toggle, `autonomy-set <level>`, `barpush.go` words | Goal: the order; added decision: one auto button |
| `orch-role.md`, `role-slack.md` | Goal: what away changes, rules each stated once |
| `overview.md`: `full` separate from away | Goal: correct the text |
| `slack-app.md`, `hub-view.md`, `template.yaml`, package docs, other `overview.md` lines | Forced by the traced changes |
| Test edits, tmuxrec recordings, file-length ratchet | Goal's Tests list, or forced |

**`Stopped` is forced.** At base, `stopRelay` kept the relay down by setting the machine presence to terminal, so no dobby tick restarted it. Doing the same now would change every orch's away state, which the goal forbids ("No change for one orch changes or tells another"). The new mark keeps the old behaviour.

## Decisions and what builds them

- **Controls** (order, away per orch, no Slack setup, none for a task): bar, `BarLine`, `away()`.
- **What sets and ends away** (toggle and verbs, channel commands, Slack message, typed line, no cross-orch effect, presence dropped, dobby and relay): all built.
- **What the orch is told** (one message, silent own text, the line, state after each restart point): all built.
- **What away changes** (`full`, `halts`, Slack, overview on return, rules in the role files, no tie to night, `overview.md`): all built.
- **Tests:**
  - Isolation within the hub and across hubs, and the toggle with no setup: `TestToggle`.
  - Mail carries the line, and only the answer is posted: `TestHook`.
  - Both states for start and restart: `TestStart_ResumesTheRecordedSession`.
  - Both states for the pointers after compact, distill and refresh: `TestWatcher_CycleFlow` and `TestResumeContext_RendersPointerPerPhaseAndWritesMark`.
  - "An idle orch gets no turn from it" has no assertion of its own that I saw. The hook only answers a prompt, so it holds by construction; I raise no finding.
- **Added after Discussion, one auto button:** built, level names kept.

No decision is left without a change.

## Findings

1. **NIT, `scope`, `internal/slackengine/start.go` (`ensure`, `countStartFailures`).** The restart-cap logic is restructured though no decision asks for it.
   - At base, a relay already at `maxStartFailures` answered `OutcomeGaveUp` at once and wrote nothing.
   - Now the wait check comes first with an extra `StartFailures < maxStartFailures` condition, and the give-up path rewrites the relay state with the same count on every call.
   - The answers are the same. Moving the `ReadRelayState` call up was enough for the `Stopped` check.
   - Fix: restore the early `OutcomeGaveUp` return and the inline count.
   - Evidence: the diff hunks of `start.go` at `@@ -212,24 +226,10 @@` and `@@ -247,6 +247,20 @@`.

## Tool calls

1. The decision record, board entry and prompt: my context held only a summary, and I needed the exact goal points.
2. The diff of `start.go`, `relaystate.go`, `relay.go`, `keeper.go`, `toggle.go`, `wiring.go`: only summarised.
3. The file list and the diff outside the Slack modules: only summarised.
4. The saved output of call 3, which was too large to show.
5. The base `stop`/`away`/`back` verbs, the scope rubric text, and the docs and role diff: base code was not in context, the rest only summarised.
6. The added test cases on away and present: test names were in context, their cases were not.
