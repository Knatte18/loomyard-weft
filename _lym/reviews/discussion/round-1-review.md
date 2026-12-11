---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D5
    summary: "D5 says the relay posts only knock-offs and replies at halts and full, but names no change to the relay, which posts every routed mail (internal/slackengine/outbound.go postMessages); the dobby's wait reminders that D4 relies on open with no opener (internal/dobbyengine/waitreminder.go:222,247), so the rule is either unenforced for explicit posts or drops D4's reminders."
    fix: "In D5, decide and state where the narrowing is enforced. Either (a) add a relay rule: internal/slackengine/outbound.go postMessages drops, at a level where slack-operator-only reads lym, a routed post whose first line opens no knock-off opener, and in the same change D5 makes the dobby's wait-reminder lines (internal/dobbyengine/waitreminder.go, the waiting-at and knock-off-open lines) open with an opener or quote the knock-off header so they still pass; or (b) keep the relay as it is and restate the rule as a convention for explicit posts, with its bound: any orch strand or hub program that outboundRoute accepts can still post any line to <shortname>:SLACK. Say what becomes of each non-opener post today (the dobby reminders, an orch's own lym creel post) under the choice, and align D4's reminder sentence with it. Add the matching acceptance criterion: under (a), a tier0 test in internal/slackengine expects a non-opener post dropped at full and a reminder line posted."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D2
    summary: "D2 rewires the one FullAutonomy hook to blocking-escalate (lym at full), but that hook also drives the Bouncer's hard-cap operator-alone mark (internal/shedadapters/bouncer.go:1778-1780), which arbiterstop.AwaitsOperator reads with no accept-held check (internal/arbiterstop/extraround.go:41-47, arbiterstop.go:233); at full a hard-cap round with an open BLOCKING finding is still routed to the operator alone while D2 gives the accept to the orch."
    fix: "In D2's blocking-escalate paragraph, split the two uses of the hook and say what each asks. The spent-budget escalation (bouncer.go blockingEscalates) asks blocking-escalate. The hard-cap operator-alone mark (bouncer.go awaitsOperator, read by arbiterstop.AwaitsOperator and sheddriver drive.go:822) asks accept-held and marks the round only where accept-held reads held, so at full with no override the round goes to the orch. Name this fifth reader of the held decision beside the four D2 lists, and add to the D2 Bouncer acceptance criterion that a hard-cap round with an open BLOCKING finding at full is not marked as the operator's alone."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md#D8
    summary: "An override of accept-held to held at halts or off narrows only circling accept: the Bouncer guards an open BLOCKING finding only through blockingEscalates (internal/shedadapters/bouncer.go:1625-1628), wired to blocking-escalate, which reads none at off and halts and which D8 closes to overrides, so lym's auto and budget accepts still pass the round; at the hard cap RoundHeld holds but held-round-hold reads none at halts, so the run is left with no pass and no hold."
    fix: "In D8, either drop held from the verdicts accept-held may take at off and halts, keeping accept-held's held override at full only where blocking-escalate already reads lym; or state that the Bouncer's hook answers true where blocking-escalate reads lym or the resolved accept-held reads held, and that held-round-hold holds a run wherever the resolved accept-held reads held. State the chosen bound in D8's Bound paragraph, and extend the D2, D3, D8, D9 table-test criterion with the halts row of the choice."
  - id: F4
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D8
    summary: "D8's key shape beam.autonomy_cells.<action>.<level> under an empty per-name map is an unknown key to configengine: yamlengine splitPerNameKey takes only a dot-free name (internal/yamlengine/set.go:561-567), splitPerNameEntryKey needs a template entry holding the rest (set.go:612-626), and templateValueAt returns nil for P.<name>.<rest> under an empty map (internal/configengine/layers.go:530-555), so lym config beam --set refuses it."
    fix: "In D8, replace the 'empty map, declared as a per-name map' sentence with a shape configengine carries, stated with its evidence. Two choices: (a) a one-level per-name map of scalars whose dot-free name joins the row id and the level, such as autonomy_cells.<action>@<level>, which splitPerNameKey (set.go:561-567) and templateValueAt's scalar rule (layers.go:543-545) accept; or (b) keep the two-level key and add to Scope In the change to internal/yamlengine (SetSparse, splitPerNameEntryKey) and internal/configengine (templateValueAt) that admits P.<name>.<level> under a per-name map with no template entry, without a template entry that would itself read as an override. Unverified: that the prune and config-check paths accept shape (a) end to end; the fix names that Plan confirms it by a test of lym config beam --set."
  - id: F5
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D8
    summary: "D8's bound 'A run's agents cannot set one, since task worktree files are never read' is false for beams: a worktree-layer lym config beam --set run in a beam worktree (env -C) has no task-strand guard, since only default and machine layer writes run refuseHubWrite (internal/configcli/configcli.go:270-290, hubwide.go:67-70), and the lookup reads the beam's tracked beam.yaml."
    fix: "In D8's Bound paragraph, replace the sentence with the true bound: the prime's Bolt file refuses a task session's write (refuseHubWrite on the default layer), and a beam's tracked beam.yaml takes a worktree-layer write from any session that reaches the worktree. Then either add a decision that internal/configcli refuses a worktree-layer write of beam.autonomy_cells from a task strand (agentname.TaskSlug non-empty), naming the operator or the beam's orch as the way forward, with a refusal criterion in Acceptance criteria; or state that nothing bounds a run's write to a beam's file and why that is accepted."
  - id: F6
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D9
    summary: "D9 does not say what stopclass.Decide answers when the level reads but an override place does not read or parse, or a beam on the chain is absent from this machine, which the chain passes over (internal/dobbyengine/tasksetting.go:54-56); read as unset, a narrowing override such as accept-held.full: held is lost and orch is granted, against D9's own bound."
    fix: "In D9, add the rule: when the level reads but any override place on the chain does not read or parse, or a beam on the chain is absent from this machine, each overridable cell answers the narrower of its shipped verdict and its unread verdict, never the shipped cell alone, and lym beam autonomy shows the place as unread. Reword D9's Bound to cover exactly that case, and add a row to the stopclass table-test criterion for a level that reads with an override place that does not."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md#D6
    summary: "D6 rests on unpinned and partly wrong Slack facts: a posted knock-off carries no sender envelope (the sender is Slack's username field) but may open with a mention prefix and is escaped (internal/slackengine/outbound.go:211-216, knockoffmention.go:117); the parent text arrives as the first message of Replies (inbound.go:89-91) but readThread skips it (inbound.go:632) and handle drops bot messages (inbound.go:682); a thread_broadcast reply is skipped in the thread read (inbound.go:635)."
    fix: "In D6, replace 'strips the relay's sender envelope' with: the parser drops a leading Slack mention <@U...> and reads the unescaped first line. State that inbound.go readThread keeps the first message Replies returns (the parent) for the thread's replies, and that a thread_broadcast reply, which reaches the orch through the top-level read, carries the parent header too or is named as reaching the orch without it. Cite each fact by file and line as above."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D5
    summary: "D5 keys the reply on an answer pending but does not say where that state lives, which process sets it on creel's delivery, or how the separate lym slack hook process (internal/slackcli/hook.go:93-116) reads and clears it; an interrupted turn fires no turn-end hook, so the pending answer posts the next turn's final text, and whether a read by id counts as delivery is unpinned."
    fix: "In D5's Reply bullet, name the source of the pending state: for example, the hook queries creel's log for messages from <shortname>:SLACK to the orch strand delivered or read since the last turn end it recorded, and records that turn end in a named file under the strand's state. Name the creel journal event that counts as delivery for each of the three paths, with its file and line in internal/creelengine. Add to the Bound that a turn the operator interrupts posts nothing, and that the next turn's final text posts in its place."
  - id: F9
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D7
    summary: "D7 gives one enforcement value per row, but rows mix kinds by cell: darn-from-triage, motif-from-note and tidy-remove-note have operator cells honoured by text and a lym cell acted on in Go (internal/dobbyengine/triage.go:86), and resume and design-question are referenced by autonomyengine/item.go rowOf yet taken by the orch on judgment, so they meet both definitions; the board entry asks per cell."
    fix: "In D7, either make enforcement per cell, code or text with its file, so a mixed row declares each column; or keep it per row and add the rule: a row is code when Go acts on every one of its cells, and a row with any cell the orch or the operator takes on judgment is text, naming its file. Under the second choice, say that the lym cells of a text row are still asked of Decide, and that the reference scan holds code rows only."
  - id: F10
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md#D8
    summary: "The Notes for the plan writer leave to Plan how internal/landingshed/finalize.go treats the new key, but configChangeNotice names every changed beam key outside unnamedBeamKeys and tells the orch to re-apply it on the parent's copy (finalize.go:927-964), so a run's ignored autonomy_cells edit in its own worktree is surfaced as a change to copy into a file the lookup reads."
    fix: "Add to D8: beamsetting gains a key constant for autonomy_cells, and internal/landingshed/finalize.go configChangeNotice lists it in unnamedBeamKeys, so a task branch's change to it is never named in the landing notice. Drop the finalize.go bullet from Notes for the plan writer."
  - id: F11
    severity: MEDIUM
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#Constraints
    summary: "The Constraints line and D6 say the knock-off header keeps one parser, but three readers of the [operator] <kind> <slug> opener exist: creelengine.openingSlug (internal/creelengine/slackpost.go:110-122), slackengine.knockOffHeader (knockoffmention.go:43-61) and the reportengine digest (reportengine/digest.go:21,307-312); D5 and D6 also drop the legacy severe halt opener both parsers still read."
    fix: "In the PATTERN-sole-parsers Constraints line and D6, state that the widened header reader is creelengine's: knockOffHeader and the digest call one exported parser in internal/creelengine that returns the kind phrase, slug and key, and openingSlug becomes a call to it. Name the legacy severe halt phrase (creelengine.LegacyKnockOffPhrase) among the openers D5 lets through, or state that it is dropped."
  - id: F12
    severity: MEDIUM
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#D2
    summary: "D2 says circling's refusal way forward names the accept-held override that set held, but under D9 held also comes from an unread level, where no override applies; the D2, D9 acceptance criterion expects the override-naming way forward when the level did not read."
    fix: "In D2, give the refusal two ways forward: under a read level, the accept-held override that set held; under an unread level, the cause of the failed read and the fix of the beam.autonomy value, as circling.go acceptHeld's reading already names. Change the D2, D9 acceptance criterion to expect the second form when the level did not read."
  - id: F13
    severity: MEDIUM
    class: consistency
    origin: handler
    location: "_lym/discussion/decision-record.md#Acceptance criteria"
    summary: "Acceptance criteria name no test for D8's new refusals (lym config beam --set outside the allowed verdicts, and the config check of a file holding one) nor for D11's re-render of AUTONOMY.md on a prime write, and the D8 criterion asks tier1 for a lookup whose tests in internal/dobbyengine/tasksetting_test.go run at tier0."
    fix: "Extend the D8 criterion: one broad test reaches both refusals, the set and the config check, and expects each to name the allowed verdicts as its way forward, at the tier of the existing configcli refusal tests. Run the D8 lookup criterion at tier0 beside internal/dobbyengine/tasksetting_test.go, unless it needs a real hub. Add to the D11 board render criterion that a lym config beam write of autonomy_cells in the prime re-renders AUTONOMY.md."
  - id: F14
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#D3
    summary: "D3 says a report line never goes to Slack, while D5 posts the whole final text of a turn that ends with an answer pending, and its bound admits that text can hold status the turn also handled."
    fix: "In D3, change 'never goes to Slack' to: is never posted to Slack as a post of its own, and reaches Slack only inside a reply's final text, as D5's Bound states."
  - id: F15
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md#D2
    summary: "D2 says every row that stays operator at halts falls under one of the five kinds, but its list omits tidy-remove-note, which reads operator at off and halts (internal/stopclass/actions.go:445-448)."
    fix: "In D2's list of kinds, add tidy-remove-note under new directions, beside note-remove-merge."
  - id: F16
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: "_lym/discussion/decision-record.md#Open risks"
    summary: "Open risks and Scope Out name task escalation-forward-settled as at Describe, but it is off the board and landed on main as commit b9333ae2c, which edits internal/loomcli/circling.go and contracts/orchrole/role-run-calls.md; the commit is not in this worktree's HEAD."
    fix: "In Scope Out, name commit b9333ae2c as the landed owner of dropping settled forwards. Replace the Open risks line with: commit b9333ae2c on main edits internal/loomcli/circling.go and contracts/orchrole/role-run-calls.md, which D1 and D2 change, so the run's merge of its parent meets it; there is no conflict of design."
---

### [BLOCKING] D5's Slack narrowing has no enforcement point and contradicts D4's reminders

**Location:** `_lym/discussion/decision-record.md` D5, with D4.

**Issue:** D5 says that at `halts` and `full` the relay posts only two kinds, knock-offs and replies, and that a knock-off reaches Slack only as an explicit post to the relay's program.
The relay filters on no opener: `internal/slackengine/outbound.go` `postMessages` posts every message that `outboundRoute` accepts, which is any orch strand or hub program.
D5 names a change to the turn-end hook alone.
D4 keeps the dobby's reminders, whose lines open `<slug>: waiting at <row> for N minutes` and `<slug>: knock-off <key> open for N minutes` (`internal/dobbyengine/waitreminder.go:222,247`), with none of the four openers.
If the relay filters on the openers, D4's reminders are dropped.
If it does not, any orch's `lym creel post <shortname>:SLACK` of a status line still reaches Slack, and D5 states no bound for it.
All four lenses raised this.

### [BLOCKING] Rewiring the Bouncer hook keeps the hard-cap operator-alone mark at full

**Location:** `_lym/discussion/decision-record.md` D2, the `blocking-escalate` paragraph.

**Issue:** `FullAutonomy` has two uses in the Bouncer.
One is the spent-budget escalation (`blockingEscalates`, `internal/shedadapters/bouncer.go:1625-1628`); the other is `awaitsOperator` at the hard cap (`bouncer.go:1778-1780`), which records the round as the operator's alone and names only the operator's ways forward in its reason, notice and brief.
`arbiterstop.AwaitsOperator` reads that mark with no `accept-held` check (`internal/arbiterstop/extraround.go:41-47`), and `arbiterstop.go:233` routes the stop to the operator.
Since `blocking-escalate` reads `lym` at `full`, the mark stays at `full`, while D2 moves the accept to the orch.
D2 lists four readers of `held` and misses this fifth one.

### [BLOCKING] A held override of accept-held at off or halts bypasses lym's own accepts and strands the run

**Location:** `_lym/discussion/decision-record.md` D8, the allowed verdicts of `accept-held`.

**Issue:** D8 lets `accept-held` take `held` in any column.
The Bouncer refuses to accept over an open BLOCKING finding only through `blockingEscalates`, and D2 wires that to `blocking-escalate`, which reads `none` at `off` and `halts` and which D8 closes to overrides.
So under `accept-held.halts: held` the Bouncer's automatic and soft-cap accepts, and the arbiter's `budget-accept` (`lym` at `halts`), still pass the round; only `circling accept` refuses.
At the hard cap, `arbiterstop.RoundHeld` reports held (`internal/arbiterstop/heldround.go:23`), but `held-round-hold` reads `none` at `halts` (`internal/stopclass/actions.go:449-452`), so nothing holds the run and no verb passes it.
The interactions and existing-paths lenses raised this.

### [BLOCKING] The override key shape cannot be written under an empty per-name map

**Location:** `_lym/discussion/decision-record.md` D8, first paragraph.

**Issue:** `yamlengine` knows `P.<name>` only for a dot-free name (`internal/yamlengine/set.go:561-567`).
It knows `P.<name>.<rest>` only when a template entry is a mapping holding `rest` (`set.go:573-626`).
`configengine.templateValueAt` returns nil for `P.<name>.<rest>` under an empty map (`internal/configengine/layers.go:530-555`).
So `lym config beam --set autonomy_cells.accept-held.full=held` is an unknown key, and the local and machine rules have no node to judge it by.
A template entry that gave the map its shape would itself read as an override.
D8 states the mechanism with no evidence.
The walkthrough, existing-paths and bound-breaker lenses raised this.

### [BLOCKING] A run's agents can write a beam's override

**Location:** `_lym/discussion/decision-record.md` D8, Bound paragraph.

**Issue:** D8 claims a run's agents cannot set an override, since task worktree files are never read.
The lookup also reads each beam's tracked beam.yaml, and a worktree-layer write there has no task-strand guard.
`refuseHubWrite` runs only on default and machine layer writes (`internal/configcli/configcli.go:270-290`), and the task-session refusal lives only in `hubWriteRefusal` (`internal/configcli/hubwide.go:67-70`).
So `env -C <beam worktree> lym config beam --set ...` from a task strand writes an override the lookup reads.
The prime's Bolt file is protected, since a write to it goes through the default layer.
The focus asked whether D8's claim holds; it does not, and the record states no bound for this path.

### [BLOCKING] D9 leaves an unreadable or absent override place unanswered, losing narrowing overrides

**Location:** `_lym/discussion/decision-record.md` D9.

**Issue:** D9 defines the answer for an unread level, and D8 defines a refused cell as unset.
Neither covers a level that reads while an override place does not parse, or a beam on the chain whose worktree is absent from this machine.
The chain passes such a beam over for every key but the account keys (`internal/dobbyengine/tasksetting.go:54-56`).
Read as unset, the operator's `accept-held.full: held` in that beam is lost, and `Decide` answers the shipped `orch`, so an accept passes over BLOCKING.
D9's Bound claims that a broken override file never grants more than the shipped unread verdict, but no decision delivers that.
The bound-breaker, existing-paths and walkthrough lenses raised this, and it answers the focus's D9 question.

### [MEDIUM] D6 rests on unpinned and partly wrong Slack facts

**Location:** `_lym/discussion/decision-record.md` D6.

**Issue:** The relay posts a knock-off's body escaped, with `<@U...> ` before it when a mention is due (`internal/slackengine/outbound.go:211-216`, `knockoffmention.go:117`).
The sender goes in Slack's username field, so the posted text carries no sender envelope; the envelope D6 names belongs to bridge messages (`bridgein.go:276`).
A prefix parser that strips an envelope misses the mention and fails on a mentioned parent.
The parent's text comes back as the first message of `Replies` (`inbound.go:89-91`), but `readThread` skips it (`inbound.go:632`) and `handle` drops bot messages (`inbound.go:682`).
A `thread_broadcast` reply is skipped in the thread read (`inbound.go:635`) and reaches the orch through the top-level read without the header.
The record pins none of these facts.

### [MEDIUM] D5's pending answer has no stated holder

**Location:** `_lym/discussion/decision-record.md` D5, the Reply bullet.

**Issue:** The turn-end hook is a separate short-lived process (`internal/slackcli/hook.go:93-116`), and its only creel read today is the prompt hook's log query (`hook.go:143`).
D5 says neither where the pending answer lives, nor what sets it on delivery, nor how the hook reads and clears it.
An interrupted turn fires no turn-end hook, so the pending answer carries over and the next turn's final text posts as the reply.
That case falls under the literal bound but goes unnamed.
Whether a read by id counts as a delivery is also unpinned.

### [MEDIUM] One enforcement value per row cannot describe mixed rows

**Location:** `_lym/discussion/decision-record.md` D7.

**Issue:** `darn-from-triage` reads `operator, operator, lym`: its `lym` cell is acted on in Go (`internal/dobbyengine/triage.go:86`), and its `operator` cells only by role text.
`motif-from-note` and `tidy-remove-note` mix the same way.
`resume` and `design-question` are referenced by `autonomyengine/item.go` `rowOf`, which fits `code`, yet the orch takes them on judgment, which fits `text`.
The board entry asks that every cell be enforced by `Decide` or name its text, and D7's per-row field cannot say this for a mixed row.

### [MEDIUM] D8 leaves the landing notice's treatment of the key to Plan

**Location:** `_lym/discussion/decision-record.md` D8, and its Notes for the plan writer.

**Issue:** `configChangeNotice` names each changed beam key outside `unnamedBeamKeys` and tells the orch to re-apply it on the parent's copy (`internal/landingshed/finalize.go:927-964`).
Landing does not carry the file, so a run's edit does not reach the beam's or the prime's file directly.
The notice would still ask the orch to copy a run's override, which the lookup ignores, into a file the lookup reads.
The focus asked whether this is left for Plan to find, and it is: the Notes say "check where the new key belongs there".

### [MEDIUM] The "one parser" premise is false, and the legacy opener goes unmentioned

**Location:** `_lym/discussion/decision-record.md` Constraints, the PATTERN-sole-parsers line, and D6.

**Issue:** Three readers of the `[operator] <kind> <slug>` opener exist: `creelengine.openingSlug` (`internal/creelengine/slackpost.go:110-122`), `slackengine.knockOffHeader` (`knockoffmention.go:43-61`) and `reportengine`'s digest (`internal/reportengine/digest.go:21,307-312`).
Widening `knockOffHeader` to the four openers duplicates `openingSlug`.
Both parsers also read the legacy `severe halt` phrase, which D5 and D6 leave out.

### [MEDIUM] circling's way forward under an unread level

**Location:** `_lym/discussion/decision-record.md` D2, the paragraph on `internal/loomcli/circling.go`.

**Issue:** D2 has the refusal name the `accept-held` override that set `held`.
D9 also gives `held` when the level did not read, where no override applies, and the D2, D9 criterion expects the same way forward in that case.
A way forward that names an override is false there.

### [MEDIUM] Acceptance criteria miss D8's refusals and D11's re-render

**Location:** `_lym/discussion/decision-record.md` Acceptance criteria.

**Issue:** D8 adds two refusals: the `--set` of a verdict outside the allowed set, and the config check of a file holding one.
D11 makes a prime write re-render `AUTONOMY.md`.
No criterion names a test for either, so the reviewer has to infer them.
PATTERN-refusal-way-forward asks that broad tests reach refusals.
The D8 lookup criterion asks for tier1, while `internal/dobbyengine/tasksetting_test.go` tests the same chain at tier0.

### [LOW] D3's report line and D5's reply text

**Location:** `_lym/discussion/decision-record.md` D3.

**Issue:** D3 says a report line never goes to Slack.
D5's Bound admits that a reply's final text can hold status the turn also handled, so a report line inside it reaches Slack.

### [LOW] D2's kinds omit tidy-remove-note

**Location:** `_lym/discussion/decision-record.md` D2.

**Issue:** `tidy-remove-note` reads `operator` at `off` and `halts` (`internal/stopclass/actions.go:445-448`), but the list of kinds, which claims to cover every such row, does not name it.

### [LOW] escalation-forward-settled has landed

**Location:** `_lym/discussion/decision-record.md` Open risks and Scope Out.

**Issue:** The task is off the board, and its commit `b9333ae2c`, "Drop review escalation and halt forwards the run has already left", is on `main` but not in this worktree's HEAD.
It edits `internal/loomcli/circling.go` and `contracts/orchrole/role-run-calls.md`.
No decision conflicts with it, so the writer settles this by citing the commit.

## Rejected

- The PATTERN-autonomy-module departure from the entry's render mechanism is no defect and no `decision` question: the PATTERN binds over the entry, and the reason that a role rendered at launch goes stale on an override holds.
- D8's premise that board writes and run profiles refuse the key holds: `internal/boardengine/task.go` and `internal/runprofile/runprofile.go` already refuse beam keys one by one, as they do `task_account`.
- D8's premise that Guard closes the key to the local layer, and that the machine layer refuses it, holds (`internal/configengine/layers.go:410-413,506-513`).
- Bound-breaker's claim 13, that the relay's quoting of only the header line is not enforceable, came without a counterexample and is covered by F7's fix.
- The named tier1 circling accept test exists: `TestWiring_SeamsReadConfigAndRecordsOverAPairHub` in `internal/loomcli/wiringfamily_pairhub_test.go` drives `circling accept` at tier1.
