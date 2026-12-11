---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md#D6
    summary: "D6 has an operator answer a knock-off by a thread reply, but the relay reads replies only in threads started within `threadRetention`, 24 hours (internal/slackengine/channelmap.go:13, inbound.go:590-600 scanThreads). D4 lets a knock-off wait with no time-out, so a thread reply under a knock-off older than a day never reaches the orch. A reply under the dobby's newer reminder line (internal/dobbyengine/waitreminder.go:222,247), which opens with no knock-off opener, reaches the orch with no header and no tie to its item."
    fix: "In D6, state how an answer to a knock-off older than `threadRetention` reaches the orch, and add its bound. Pick one of two. (a) The thread scan in internal/slackengine/inbound.go also reads the threads of every knock-off post the relay posted and whose item is still open, whatever its age. Name where the relay keeps the open posts' thread timestamps, and what ends a thread's read (the item's end event, as D6 already names for the reminders). (b) `readThread` also takes as a parent a dobby knock-off reminder line, `<slug>: knock-off <key> open for N minutes` (waitreminder.go:247), and quotes as the header the slug and key that line names. D6 then states that a reply under the original knock-off past 24 hours is not read, and that the operator answers under the latest reminder or top-level naming the slug. Under (b), also say what a reply under a `<slug>: waiting at <row>` line (waitreminder.go:222) carries. Extend the D6 acceptance criterion to the chosen path: under (a) a thread reply under a knock-off posted more than 24 hours earlier reaches the orch with its header, under (b) a thread reply under a knock-off reminder line does."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    carries: F8
    location: _lym/discussion/decision-record.md#D5
    summary: "D5's pending answer counts any creel `read` of a message from `<shortname>:SLACK`, but the relay mails orch strands its own `[slack relay]` notices from that same program mailbox (internal/slackengine/inbound.go:28,663; outbound.go:413; keeper.go:623; holder.go:564; bridgechannel.go:204; relay.go:347; mailbox at internal/slackcli/wiring.go:389). So after the orch reads a notice, its next turn's final text posts to Slack at halts and full, against D5's Bound, and a notice about a refused prime channel can feed another. D5 also defers a fact the code answers (`Unverified: that creelengine.LogFilter selects read events…`), and omits creel's Stop-claim delivery path and the hook order it relies on."
    fix: "In D5's Reply bullet: (1) Count only a `read` event whose message's subject does not open the relay's notice prefix `[slack relay]`. That prefix is `relayNoticePrefix`, unexported in internal/slackengine/inbound.go:28. Say that slackengine exports it, as a constant such as `slackengine.RelayNoticePrefix` (new), for internal/slackcli to read. The operator's forwarded text carries no prefix (inbound.go:767-777). (2) Replace the `Unverified: … Plan confirms it or adds the filter` sentence with the researched fact. `creelengine.LogFilter` holds ID, From, To and Since and no event field (internal/creelengine/log.go:69-74). A read event's entry takes From from the message's sender and To from its holder (internal/creelengine/fold.go logEntryFor). So the hook queries `LogFilter{From: <shortname>:SLACK, To: <orch strand>, Since: <last turn end>}` and keeps entries whose Event is `read` and whose Subject does not open the prefix. (3) Add creel's Stop claim to the delivery paths: its Ack journals the read (internal/creelcli/hookread.go:156, internal/creelengine/verbs.go:506-580). Also state that the Slack turn hook runs before creel's Stop delivery inside the merged Stop command (internal/shuttleengine/claudeengine/settings.go `creelStopHookCommand`), so mail handed at a Stop is journaled after the recorded turn end and the next turn end posts the answer. (4) Pin `A turn the operator interrupts fires no turn-end hook` to Claude Code's hooks documentation for the Stop event, or drop the claim; the documentation's exact wording is unverified here. Reword the Bound to say a reply follows only a forwarded operator message, never a relay notice. Extend the D5 acceptance criterion: a turn that ends after a `[slack relay]` notice was read posts nothing."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    carries: F10
    location: _lym/discussion/decision-record.md#D8
    summary: "D8 keeps `autonomy_cells` out of the landing notice by listing it in `unnamedBeamKeys`, but `configengine.ChangedKeys` flattens each file to leaf keys such as `autonomy_cells.accept-held@full` (internal/configengine/changedkeys.go:92-103), and `configChangeNotice` matches with an exact `slices.Contains(unnamedBeamKeys, key.Key)` (internal/landingshed/finalize.go:950). So every changed cell is still named, and the orch is told to re-apply it on the parent's copy."
    fix: "In D8's landing-notice sentence, say that `configChangeNotice` in internal/landingshed/finalize.go leaves out a beam key that equals beamsetting's new `autonomy_cells` key constant or opens with that key followed by a dot. Say why: `ChangedKeys` reports leaf keys, and the existing exact match over `unnamedBeamKeys` covers only scalar keys. Keep the rest of the sentence."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:interactions
    carries: F9
    location: _lym/discussion/decision-record.md#D7
    summary: "D7 gives each row one enforcement value, but `slack-operator-only` is held two ways. Go acts on its `lym` cells only in the turn-end hook (internal/slackcli/wiring.go:154-155), and D5's Bound says the role text alone holds the orch to knock-offs. Under D7's reference scan the row reads `code` and passes, while its new text, `post to Slack only knock-offs, their reminders and the orch's replies…`, claims more than code holds."
    fix: "In D7, after the sentence on mixed rows, add: a row whose text also binds the orch's own steps through role text is `text`, naming its file, even when Go acts on its `lym` cells. Then name `slack-operator-only` as such a row, naming contracts/orchrole/orch-role.md, and say that its `lym` cells are still asked of `Decide` by the turn-end hook."
  - id: F5
    severity: LOW
    class: design
    origin: handler
    carries: F4
    location: _lym/discussion/decision-record.md#D8
    summary: "D8 leaves a fact the design rests on for Plan (`Unverified: that the prune and config-check paths accept the shape end to end; Plan confirms it`). The repository already holds a per-name map of scalars with an empty template entry that runs those paths: the env module's `vars: {}` (internal/envconfig/template.yaml:5, internal/envconfig/config.go:51-52)."
    fix: "In D8, replace the `Unverified: … Plan confirms it with a test of lym config beam --set.` sentence with the evidence. The env module declares `vars` as a per-name map of scalars with an empty template entry (internal/envconfig/template.yaml:5, internal/envconfig/config.go:51-52), and its set, prune and check run through the same `yamlengine` and `configengine` paths. The `autonomy_cells` map takes the same shape in the beam module, and the D8 configcli acceptance criterion's `lym config beam --set` covers it. Unverified here: I read no prune or check test over `env.vars`; the evidence is that the key ships and loads."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: open
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: open
  - id: F9
    status: open
  - id: F10
    status: open
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
---

### [BLOCKING] A thread reply to a knock-off older than a day never reaches the orch

**Location:** `_lym/discussion/decision-record.md#D6`

**Issue:** D6 makes the thread reply under a knock-off the answer path, with the parent's header quoted.
The relay scans only threads whose parent was posted within `threadRetention`: `scanThreads` reads History from now minus that window (`internal/slackengine/inbound.go:590-600`), and `threadRetention = 24 * time.Hour` (`internal/slackengine/channelmap.go:13`).
D4 lets a knock-off at `full` wait with no time-out, so the operator can answer a knock-off older than 24 hours in its thread, and that answer is lost with no notice to anyone.
For an old knock-off, the only recent post is the dobby's reminder line (`internal/dobbyengine/waitreminder.go:247`), which opens with no knock-off opener.
A reply under that line is read but carries no header, so the orch gets the answer with no item.
All four lenses reached this independently.
It sits on D6's thread-reply bullet, which the round-1 fix rewrote.

### [MEDIUM] Relay notices count as operator answers, and D5 defers facts the code answers

**Location:** `_lym/discussion/decision-record.md#D5`

**Issue:** This carries F8.
The fix named a source for the pending state, but the source is too wide.
Every `[slack relay]` notice is posted to an orch from the same `<shortname>:SLACK` mailbox that forwards operator text (`internal/slackengine/inbound.go:663-664`, `outbound.go:413`, `keeper.go:623`, `holder.go:564`, `bridgechannel.go:204`, `relay.go:347`).
After the orch reads one, the hook posts the next final text to Slack, which D5's own Bound and the board entry's narrowing rule out.
`postDroppedLine` mails the prime's orch such a notice when the prime's channel is refused (`outbound.go:394-416`), so a reply posted after the notice can be refused and dropped again, raising another notice.
The interactions lens rated this BLOCKING because of that loop.
I keep it at MEDIUM, the most a carried F8 may hold: every turn of the loop costs the relay's refusal cap, and it runs only while the prime's channel stays refused.
The `Unverified` LogFilter sentence leaves Plan a fact the code settles (`internal/creelengine/log.go:69-74`, `fold.go` `logEntryFor`).
The list of delivery paths also leaves out creel's Stop claim, which comes out right only because of the hook order in `creelStopHookCommand`.

### [MEDIUM] The landing notice still names changed override cells

**Location:** `_lym/discussion/decision-record.md#D8`

**Issue:** This carries F10.
The fix added the key to `unnamedBeamKeys`, but the notice compares leaf keys exactly (`internal/landingshed/finalize.go:950`).
`ChangedKeys` reports `autonomy_cells.<cell>` leaves (`internal/configengine/changedkeys.go:92-103`), so the exact match misses every one of them.
Example: a beam forks from a prime that holds an override and then changes it.
Base and parent both hold the key, so the beam-landing skip at `finalize.go:951` does not apply either, and the notice tells the orch to copy the beam's cell to the parent.

### [MEDIUM] `slack-operator-only` fits neither enforcement value

**Location:** `_lym/discussion/decision-record.md#D7`

**Issue:** This carries F9: a row still mixes enforcement kinds, now by enforcer rather than by cell.
The turn-end hook asks `Decide` for the row (`internal/slackcli/wiring.go:155`), so D7's scan marks it `code`.
D5 says nothing in code bounds the orch's own `lym creel post` to the relay, and role text alone holds it.
So the overview would show `code` for a row whose text covers what the orch posts.

### [LOW] D8 leaves the key shape's end-to-end acceptance to Plan

**Location:** `_lym/discussion/decision-record.md#D8`

**Issue:** This carries F4.
The key shape is now one configengine carries (`internal/yamlengine/set.go:561-568`, `internal/configengine/layers.go:543-545`), but the record still says `Unverified … Plan confirms it`.
The rubric counts a deferred research question as a finding.
The env module's `vars: {}` per-name scalar map (`internal/envconfig/template.yaml:5`) is the precedent that answers it.
Round 1's own fix asked for that `Unverified` wording, so this stays LOW.

## Focus directive verdicts

- D5 and D4, Slack narrowing: the record now keeps the relay unfiltered, states that reminders still post, and states the bound that role text alone holds the orch's own posts. Not a defect, except for the pending-answer source (F2).
- D2, the Bouncer's hook: the spent-budget escalation asks `blocking-escalate` and the hard-cap mark asks `accept-held`. At `full` a hard-cap round with an open BLOCKING finding goes to the arbiter's extra round, and then to the orch. Not a defect.
- D8 with D2, `held` at `off` or `halts`: refused now, so no round is left with no pass and no hold. Not a defect.
- D8, the key shape: `<action>@<level>` passes `splitPerNameKey` and `templateValueAt`. The evidence gap is F5.
- D8, who can write an override: the task-strand worktree refusal and the prime's `refuseHubWrite` hold as stated. Not a defect.
- D9 with D8, an unread place: each overridable cell answers its narrowest allowed verdict, and a narrowing override is never lost. Not a defect.
- D6, the knock-off header: the Slack facts hold (`inbound.go:89-91,632,682`, `outbound.go:211-216`), but the thread window breaks the path (F1).
- D5, the pending answer: state file, writers and interrupted turn are named. The delivery-path gaps are in F2.
- D7, one enforcement value per row: holds for every row but `slack-operator-only` (F4).
- D8, the landing notice: decided, but the decided mechanism does not work (F3).

## Rejected

- The interactions lens's BLOCKING severity on the relay-notice defect: kept as F2 at MEDIUM, because the carry rules allow no higher severity than F8's, and the reasoning is in F2's block.
- The walkthrough lens's separate MEDIUM on the reminder-line reply having no header: merged into F1, since F1's fix covers it.
- The bound-breaker and walkthrough lenses' LOW on the Stop-claim path: merged into F2's fix, item (3).
