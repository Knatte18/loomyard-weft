---
verdict: BLOCKING
prior:
  - id: F13
    status: withdrawn
    answer: "Rebuttal accepted. The arbiter prompt's budget rules run in order (contracts/stencils/loom/loom-template-arbiter.md:213-219): an unreadable input hands on first, then a round whose every open BLOCKING entry is deferred hands on when the accept is closed, and only then does the continue rule apply. RuleBudget (internal/arbiterstop/budget.go:37-62) agrees on what it covers: it closes both options for an unreadable input, closes the accept for a live red gate, and leaves MayContinue true over a red gate with every finding deferred until ContinueSpent, as the rows `live red closes the accept at halts` and `deferred blocking closes the accept at full` pin. D2's clause states the prompt's order, so it is not false. The arbiter's two clarifying edits are not applied in the record; F18 carries them."
  - id: F14
    status: resolved
    answer: "The added entry now has carriers: a Scope In line, the operator-only part of D3, D2, D5, D6 with D7 and D8 pointing at it, D10, D12, Auto-mode assumptions and the D3 acceptance criterion; the facts are in the support log. The fixer's three departures stand (run relay at every level; classing in `sheddriver`). The remaining defects of the carriers are raised as F15, F16 and F17."
findings:
  - id: F15
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:127
    summary: "D3 has the driver class a tenter refusal by an error matching `tenting.ErrRefused`, but `classOf` sees only the stop's string fields and reads no class from error text, and the record leaves how the failed launch reaches the driver as a stop for the plan to read."
    fix: "In D3's first bullet (lines 127-133), replace the classing by an error matching `tenting.ErrRefused` and the closing sentence `the plan reads which it does today` with the mechanism, read and recorded with its evidence. (1) Name the carrier: `classOf` and `lymClassOf` read only the string fields of `Stop` (internal/sheddriver/driverules.go:48-57) and read no class from a reason's or an error's text (driverules.go:365), and a failed stop reads its class from `stop.Transient` (driverules.go:363). So name the new value of `shedengine.TransientClass` (internal/shedengine/transient.go:14-41) that marks an approval refusal, and name where it is set: where `refusedStart` builds the approval refusal (internal/shuttleengine/tenter.go:258), never where the socket probe error is built (tenter.go:233-236), which names no approval. (2) Record how a failed launch reaches `sheddriver` as a `Stop`, reading `persistFailed` in internal/shedengine/persist.go:95 and `Class` in internal/shedtransient/shedtransient.go:34, and put the result and its evidence in the support log's facts section in place of the line `Unverified: how the failed launch surfaces as a stop`. (3) In the D3 criterion's `classOf` row (line 606) name the `Stop` field the row sets, since the row builds a `Stop` and not an error. Unverified: whether a new transient class keeps `classOf`'s order (a failed stop passes `lymClassOf` before the other cases) and whether `DriverBounded` (internal/shedengine/transient.go:46) would re-step the launch before the stop is classed; the fixer must read both and record the answer. When a transient class cannot carry the refusal, record the carrier that can, with the code that sets it."
  - id: F16
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:143
    summary: "D3 says the halt's knock-off post names the commands of its way forward, but `knockOffHaltLine` gives a fixed way forward and the error cut to 200 characters, and `refusedStart` puts `lym tenter approve` at the end of a long message, so the post names no command today and no Decision changes it; the claim that the hold keeps the post out of no path is also unpinned."
    fix: "In D3's Slack bullet (lines 143-145), add the change the post needs. `knockOffHaltLine` (internal/dobbyengine/knockoff.go:759-768) ends in the fixed way forward `reply here with how to settle it` and adds the child's error cut to `runNoticeErrorMax` of 200 characters (internal/dobbyengine/runnotice.go:30), while `refusedStart` (internal/shuttleengine/tenter.go:259) puts the approve command last, after tenter's own output. State that the post of a halt of class `operator-step` carries the commands of its way forward whole, name the field they are read from (`ChildReading.Error` at runnotice.go:79, or a field the fix adds), and say that the run relay reads the same source for the user note. Also pin the hold's effect on the post: `knockOffRun` posts a halt outside its `pause.Covered` branch (knockoff.go:376-407), but `knockOffs` hands a run whose batten state is `paused` to `holdKnockOffs` alone (knockoff.go:326-327) and never reaches that post. Record that a `lym tender pause --hold` over a run whose child is halted leaves batten's state `running`, with the code that shows it, or name what posts the knock-off when it does not. Make the D3 criterion's flow test (line 608) check the post with the hold already in place. Unverified: whether the hold changes batten's state to `paused`; read internal/tendercli/cli.go and the pause refusal path in internal/battenshed, and record the result in the support log with the other facts. The stall-chain claim in the log (`Unverified: that the run watch's stop line for a paused run reaches no piecer`) is left to the criterion's no-nudge, no-piecer, no-chase check; keep that check."
  - id: F17
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:277
    summary: "D6's channel at full is a post opening with `slackengine.OperatorPostPrefix` and never the knock-off prefix, which the relay never mentions the operator on; the stated reason for refusing the knock-off form, that a board item lacks a run slug and stop key, is false, and no verb or level-free source of the channel is named."
    fix: "In D6 (lines 277-283), replace the post `opening with the operator marker slackengine.OperatorPostPrefix, never the knock-off prefix` with the keyless knock-off line the orch role already has for the entry's step left to the operator: `[operator] knock-off <item slug>:`, posted with `lym creel post` to `<shortname>:SLACK` (contracts/orchrole/orch-role.md, sections `Knock-offs` and `Reaching Slack`, which allow no other `[operator]` line a knock-off). The relay mentions the operator only on a first line that opens `slackengine.KnockOffPrefix` (internal/slackengine/outbound.go:184-225, knockoffmention.go:31-50), so a post that opens with the bare marker pings no one; and `ParseKnockOffHeader` accepts a keyless post (internal/creelengine/slackpost.go:155-180), with the slug word any slug. Drop the support-log reason that `KnockOffPrefix` needs a run slug and stop key. Name the `stopclass` function that answers the channel for an item's level, so that no level compare lands outside `stopclass` (Constraint `PATTERN-autonomy-table`: no production Go file outside internal/stopclass compares a level); D6 says `names the channel by the item's level` and names no such function. Change the Review criterion at line 621 to the knock-off line and the verb. Unverified: whether orch-role.md's rule that a knock-off line carries only run halts and the entry's step left to the operator needs a clause for a triage or tidy item; the fixer must read the `Knock-offs` section and state in D11's role-file change what it gains. When the parent wants a post that mentions no one, that is a choice to record with its reason, since the operator is not assumed present at `full`."
  - id: F18
    severity: BLOCKING
    class: consistency
    location: _lym/discussion/decision-record.md:66
    summary: "The arbiter's added entry for F13 orders two clarifying edits to D2's arbiter bullet and to the D2, D3 criterion, but neither is applied, so the body and the entry disagree and the entry reads as an open instruction."
    fix: "Make the two edits the entry `F13: D2's deferred-round clause states the arbiter prompt's order, not RuleBudget` gives, and leave the entry as the record of why. In D2's arbiter bullet (line 66), replace `a round with an unreadable input, and one whose every open BLOCKING finding is deferred while the accept is closed, go to the run's parent at once;` with the entry's replacement clause, which names RuleBudget's own answer and the arbiter's hand-on rule. In the D2, D3 criterion (line 586), replace `that a red-gate round whose open BLOCKING findings are all deferred goes to the parent at once,` with the entry's replacement. Make the criterion name what the test asserts: the accept and continue RuleBudget leaves open (internal/arbiterstop/budget_test.go rows) and the rule order in the rendered arbiter prompt (internal/shedarbiter/prompt_test.go), since the accept and the hand-on are the arbiter agent's verdict and no Go code applies the order. Unverified: that a tier1 Go test can drive an arbiter's verdict; none was found in internal/arbiterstop, internal/shedarbiter or internal/loomcli, so the fixer must read for one and, when none exists, name the pinned parts as above. On unchanged code the test as a whole fails at `full`, where RuleBudget closes the accept (`green round closes the accept at full`), while its red-gate hand-on assertion alone passes; the criterion must keep an assertion that fails there."
---

### [BLOCKING] D3 detects the operator-only step by a fact the driver cannot read

**Location:** `_lym/discussion/decision-record.md:127`

**Issue:** D3 says a launch tenter refuses with an error matching `tenting.ErrRefused` halts its run as class `operator-step`, classed in `classOf`.
`classOf` takes a `Stop` of string fields and decides from the stop's state, its transient class and the driver's facts; `lymClassOf` states that no class is read from a reason's or an error's own text.
No `errors.Is` is possible on a persisted stop, so the record's rule cannot be carried out as written.
The record leaves the one question the whole carry depends on, whether and how a failed launch reaches the driver as a stop, to the plan, and the support log still marks it `Unverified`.
That is a deferred research question on the design's trigger, and the added entry's F14 fix asked the fixer to read it.

### [BLOCKING] The knock-off post names no command, and the hold's effect on it is unpinned

**Location:** `_lym/discussion/decision-record.md:143`

**Issue:** D3 rests the Slack channel on the halt's knock-off, whose body it says names the same commands as the user note.
The code's body is fixed text plus the child's error cut to 200 characters, and the tenter refusal's message puts `lym tenter approve` after tenter's own output, so the commands are usually cut.
No Decision changes the post, yet the criterion checks that it names them.
The claim that the hold does not keep the post back holds for `knockOffRun`, but `knockOffs` skips that function for a run whose batten state is `paused`; whether a hold produces that state is neither recorded nor pinned.
The support log lists both facts as unverified.

### [BLOCKING] D6's Slack channel mentions no one, and its reason against the knock-off form is false

**Location:** `_lym/discussion/decision-record.md:277`

**Issue:** D6 sends an `operator` item at `full` to Slack as a post opening with the bare operator marker.
The relay mentions the operator only on a first line opening the knock-off prefix, and the orch role allows Slack only the knock-off, held, split-ready and merge-ready lines, each posted with `lym creel post` to the Slack program.
The fixer's reason for avoiding the knock-off form, a board item having no run slug and stop key, does not hold: a keyless knock-off naming any slug is valid and is how the orch role already puts an entry's step to the operator.
D6 also names the channel by the item's level without naming the `stopclass` answer that gives it, which leaves a level compare outside `stopclass` as the natural implementation.

### [BLOCKING] The arbiter's clarifying edits to D2 and its criterion are not applied

**Location:** `_lym/discussion/decision-record.md:66`

**Issue:** The added entry on F13 rules that D2 keeps its rule and orders two edits so the record cannot be read as a claim about RuleBudget.
Line 66 and the criterion at line 586 still read as before the ruling, while the entry beneath says to change them.
The arbiter prompt's order does support D2's rule, so the defect is the unapplied edits and a criterion that names no assertion a Go test can make over the arbiter's verdict.
