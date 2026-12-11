```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism end to end on one concrete case.

**Findings**

1. **BLOCKING — D5.** A reply to an operator message can still miss Slack, because the turn mark depends on how the mail arrives.
   - Creel delivers a program's mail in two ways, per `creelengine.MessageLine`'s doc in `internal/creelengine/reminder.go`. It is typed as a notice into an idle pane, or it is handed over as mail at a tool boundary.
   - `promptHook` in `internal/slackcli/hook.go` returns early on every prompt that opens `[creel]`. It only ever sees the typed case.
   - Case: the orch is mid-turn when the operator's Slack message arrives. The mail is handed over at a tool boundary, so no prompt carries it and the turn is never marked. The orch's answer in that same turn posts nothing to Slack.
   - Case: the orch answers in a later turn, after a fork's result wakes it. That turn is unmarked too.
   - A body over 4096 bytes is not carried at all, only reminded by id, so the reminder line is the prompt.
   - Purpose missed: the "orch's direct replies to the operator's own messages" do not reliably reach Slack. D5's bound also states the opposite of what happens.
   - The record needs to mark from creel's delivery record, meaning mail from `<shortname>:SLACK` delivered to the orch since its last posted reply, whether typed, handed at a tool boundary or read through a reminder. Or it needs another rule that covers those paths.

2. **MEDIUM — D2 and D9.** Moving `accept-held`'s unread column to `off` lets an accept over an open BLOCKING finding pass whenever the level fails to read.
   - `acceptHeld` in `internal/loomcli/circling.go` refuses only when `stopclass.Decide(...) == stopclass.VerdictHeld`.
   - With unread set to `off`, an unread level now answers `operator`. That is not held, so the accept passes for whoever runs it.
   - Before, unread answered `full`, which is `held`, and the accept was refused.
   - The record calls `off` "most restrictive", but the code treats `operator` as permissive, since it cannot check the operator's word. A guard is weakened on read failure and the record states no bound for it.
   - Fix: keep an unread level answering a refusing verdict for this row, for example a `held` unread value, or state the bound explicitly.

3. **MEDIUM — D8.** The nearest-place resolution reads the task worktree's own tracked `beam.yaml`, which goes stale and also widens what an agent can change.
   - Step 1: the task worktree forks its `beam.yaml` from its parent. `PATTERN-config-layers` says so for `beam.window_placement`: "the parent's as it stood at the fork".
   - Step 2: the operator then changes an override in the beam's or prime's file.
   - Step 3: the task's copy is nearest and wins per cell, so the operator's change never reaches running tasks. That defeats "the operator changes a cell through config".
   - Also, a run's agent can edit its worktree's tracked `beam.yaml`. The record's bound says only the operator commits that file and review sees it. In fact the run's own landing carries the edit onto the parent branch.
   - Fix: read overrides only from beam worktrees and the prime's Bolt file, not from a task worktree's files, or treat the forked copy as the parent's.

4. **MEDIUM — D6.** The header parser cannot read most of the openers D6 relies on.
   - `knockOffHeader` in `internal/slackengine/knockoffmention.go` parses only `KnockOffPrefix` and the legacy prefix.
   - Case: the operator replies in the thread under an `[operator] held <slug>:` post, or under `split ready` or `merge ready`. The parser returns `ok=false`, and with "the same parser" nothing gets quoted.
   - Purpose met only for `knock-off` posts. Either D6 extends the sole parser to all four openers, or it narrows its claim.

5. **LOW — D6.** I did not confirm that a lym-posted parent's Slack text still opens with the header.
   - The relay posts "as `<machine>::<sender>`". If that is a text prefix rather than a username, the first-line header parse fails on the parent post.
   - The record should state the posted text form, or say that the parser strips the envelope.

6. **LOW — D11.** `AUTONOMY.md` shows only the root's chain, but D8 resolves per task and per beam.
   - An override set in a beam's `beam.yaml` never appears on the page, and a write in a beam worktree does not re-render it.
   - The purpose ("each overridden cell with the layer it comes from") is met only for the root. The record should say the page is root-only.

**Each decision, the case I used, and the result**
- D1: an accept over BLOCKING at `full`. The role step that drops the task to `halts` is removed and the accept passes under D2. Met.
- D2: an accept over BLOCKING at `halts` and `full`. Met for a read level, broken for an unread one (finding 2).
- D3: a resume settled at `halts`. The `reports` flag renders as `orch, reports` and the role's line 92 has the orch report in the pane. Met.
- D4: a held round at `full`. `held-round-hold` holds the run, the dobby reminds, and other runs go on. Met.
- D5: an operator message arriving while the orch is mid-turn. Not met (finding 1).
- D6: a thread reply under a held post. Not met (finding 4). Under a knock-off post it is met, subject to finding 5.
- D7: the `queue-move` row marked `text`. Met. The scan for `code` rows rests on the existing syntax-only walk.
- D8: a prime override changed after a task forked. Not met (finding 3).
- D9: the `circling` caller passes overrides along with the level. Met for a read level. Unread falls back as finding 2 describes.
- D10: a `queue-move` rule naming its row id, with the orch reading `lym beam autonomy`. Met.
- D11: an override set in the prime's Bolt `beam.yaml`, then `lym config` re-renders through `hubgeom.BoardSettingKeys`. Met for the root, partial otherwise (finding 6).
- D12: glossary edit. Nothing to run. Met.

**Tool calls**
- Read `knockOffHeader` and grepped the format in `outbound.go`, because my context lacked the header parser's accepted prefixes and the post text form.
- Read `promptHook` in `internal/slackcli/hook.go` and grepped `circling.go`'s verdict checks, because my context lacked the prompt hook's creel-line handling and the refusal condition.
- Grepped for `LinePrefix` in `creelengine`, because my context lacked where creel's line format lives.
- Read `internal/creelengine/reminder.go` lines 20–80, because my context lacked how creel delivers mail (typed notice versus tool-boundary hand-over).
