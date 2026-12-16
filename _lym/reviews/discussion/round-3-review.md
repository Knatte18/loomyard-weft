---
verdict: BLOCKING
findings:
  - id: F13
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:65
    summary: "D2 says a round whose every open BLOCKING finding is deferred while the accept is closed goes to the run's parent at once, but RuleBudget leaves the continue open there until the segment's one continue is spent, and the D2, D3 criterion asks a test for the same false behaviour."
    fix: "In D2's arbiter bullet (line 65), replace `a round with an unreadable input, and one whose every open BLOCKING finding is deferred while the accept is closed, go to the run's parent at once;` with `a round with an unreadable input goes to the run's parent at once, since RuleBudget in internal/arbiterstop/budget.go closes both options for it;` and keep the next clause that any other round goes there only once that continue is spent or refused. Add the fact beside it: a round whose every open BLOCKING finding is deferred while the accept is closed, such as one with a red gate, keeps the continue open until the segment's one continue is spent, as the `live red closes the accept at halts` and `deferred blocking closes the accept at full` rows of internal/arbiterstop/budget_test.go pin. In the D2, D3 acceptance criterion (line 521), replace `that a red-gate round whose open BLOCKING findings are all deferred goes to the parent at once` with `that a red-gate round whose open BLOCKING findings are all deferred leaves the continue open, and goes to the parent once the segment's one continue is spent`. Unverified: the round past a spent continue with a red gate and all findings deferred was read in RuleBudget only, not driven, so the criterion's test must still fail when the rule is broken."
  - id: F14
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:233
    summary: "The parent's added entry on operator-only steps at full has no carrier: no Scope item, Decision or acceptance criterion builds the Slack post, the user note or the hold with the step as its reason, and D6, D7 and D8 still end an `operator` item at the orch with only an instruction to put it to the operator, which the entry says never counts."
    fix: "Carry the added entry `Operator-only steps at full reach the operator, never only the orch` into the record. (1) Add a Scope In line for it. (2) Add one Decision, placed at D3 beside the run relay's hold of a `settle: operator` halt (D5), that states for a run waiting on a step only the operator can take, such as `lym tenter approve`: at `full` lym posts it to the operator by Slack and files a user note on the board, both naming the exact commands; the run is held with that step as its reason; the stall watch, piecer and chase skip a run held so, and other work goes on. Name which part posts and files, through which verb or client, and bound it as D6 bounds the module's writes. The fixer must read, and record with the evidence, how a run waiting on an approval is detected today, how a hold stores its reason, which board verb files a user note and how the stall chain reads a hold; none of these is read in this review (only the header of internal/dobbyengine/runstall.go was). (3) In D6's `operator` branch, D7's instruction for triage lines whose cell reads `operator`, and D8's refusal way forward, state that at `full` the instruction names Slack and a user note as the channel and the orch's chat does not count; at `halts` the orch's own report stays as D3 has it. (4) Add an acceptance criterion naming the test: a tier1 flow at `full` with a run waiting on an operator-only step checks the Slack post and the user note name the commands, the run reads as held with the step as its reason, and no nudge, piecer start or chase fires over it. If the parent means this run to build only part of it, record which part: that is the parent's call, so the fixer states the part in the Decision and marks it for the parent only if the record cannot settle it."
prior:
  - id: F1
    status: resolved
    answer: "D2 now gives `budget-accept` as `lym` at `halts` and `none` at `full`, matching internal/stopclass/actions.go and RuleBudget, names the new escalation at `halts`, says the arbiter hands on only once the continue is spent or refused, lists a hub at `full` as getting the accept, and D10's notice names both. The D2, D3 criterion carries the continue clause. A separate false sentence in the same bullet is F13."
  - id: F2
    status: resolved
    answer: "D8's Triage bullet states the four end rules; the claims on `startTriageAgent` removing a bare record at the next start and `endTriageAgent` removing the record match internal/dobbyengine/triageagent.go, and the dobbyengine criterion covers the deadline mail once, the record's removal and the refused write of an ended strand."
  - id: F3
    status: resolved
    answer: "D7 states the title filter and the per-note split of levels by verdict, matching `covered` and `postTriage` in internal/dobbyengine/triage.go; D8's verb leaves out and names the notes it may not take, refuses only when none is left, and D7 and D6 drop such a line unmailed; the module flow test row is added."
  - id: F4
    status: resolved
    answer: "D10's drift bullet gives each worktree file its own marker committed with the drop and the local layer a per-machine marker as `carryAutonomyLevels` in internal/hubreconcile/reinterpret.go does; the mid-merge worktree is in the D1, D10 criterion. The marker's file name is left to PATTERN-lym-files, a naming choice for the plan."
  - id: F5
    status: resolved
    answer: "D7 makes a sweep line only while the module runs and gives a triage line of a `module` cell with no module the run relay's instruction to put it to the operator; D8's verb refuses where the worktree's own level does not run the module."
  - id: F6
    status: resolved
    answer: "Accepted as fixed differently: D8's Intake bullet has the verb print left-out open issues each marked untrusted where it is, and keep a named waiting issue out only while the listing shows it untrusted, which is what `listIntake` in internal/dobbyengine/intake.go does; D7 ties the timer to scheduling as internal/dobbyengine/loop.go does for `intakeStep`; the criterion has the second interval."
  - id: F7
    status: resolved
    answer: "D8's Release bullet states that an offer compares `revised` of the draft, and of the project and each member, matching `offerFingerprint` in internal/autonomyengine/release.go; D5 converts the carried maps and names the bound; the D5 criterion carries an already offered draft with no second offer."
  - id: F8
    status: resolved
    answer: "D4 keeps the five `noOverride` rows of internal/stopclass/actions.go closed at both levels, gives PATTERN-landing as the reason for `end-review`, and the D1, D4 criterion pins that they take no override."
  - id: F9
    status: resolved
    answer: "D4 limits the orch's own step at `full` to what a mail hands it, names `research-note` and `note-remove-merge` as the two rows that give it steps itself, and says lines leave out a research note as `orchPromotesResearch` in internal/dobbyengine/triage.go decides, so the orch finds it on its own reads."
  - id: F10
    status: resolved
    answer: "Accepted as fixed differently: D5 removes the old tick record, reads the `AUTONOMY` mailbox once at the takeover and in full, as `GoClient.ReadAll` in internal/creelcli/goclient.go acknowledges all unread mail, and sends a taken-over held halt on an escalated round to the orch unrelayed, which leaves no run halted without a line."
  - id: F11
    status: resolved
    answer: "D8's Tidy bullet keeps the per-report memory written as each removal succeeds and mails from it when a report is handed over again, and D7 says a tidy report whose mail failed is handed over again."
  - id: F12
    status: resolved
    answer: "D12 no longer carries the sentence on promote and release, Open risks reads `None is open.`, and the support log marks Q11 resolved by the parent's added entry on F25 and names that entry in its Review rounds line."
---

### [BLOCKING] D2 claims a deferred round with the accept closed goes to the parent at once, which RuleBudget does not do

**Location:** `_lym/discussion/decision-record.md:65`, and the D2, D3 criterion at line 521.

**Issue:** D2 says the arbiter's budget rules keep their order and that a round whose every open BLOCKING finding is deferred while the accept is closed goes to the run's parent at once.
`RuleBudget` in `internal/arbiterstop/budget.go` closes both options only for an unreadable input.
For a red gate with every finding deferred, and at `full` today with a green gate, it closes the accept and leaves `MayContinue` true until the segment's one continue is spent.
`internal/arbiterstop/budget_test.go` pins this in the rows `live red closes the accept at halts` and `deferred blocking closes the accept at full`, both with `wantContinue: true`.
The record asks for no change to that rule, so the plan would build a rule that contradicts the code, and the criterion's test would fail on unchanged code.

### [BLOCKING] The parent's added entry on operator-only steps at full is carried by no Scope item, Decision or criterion

**Location:** `_lym/discussion/decision-record.md:233` (D6's `operator` branch); the added entry stands at line 460.

**Issue:** The entry says that at `full` a step only the operator can take reaches the operator by Slack and as a user note naming the exact commands, that the run waiting on it is held with the step as its reason so the stall watch, piecer and chase leave it alone, and that telling the orch in chat never counts.
Nothing in Scope, D2 to D12 or the acceptance criteria builds this or says which part posts, files or holds.
D2 runs the stall chain at every level with no exemption for such a hold.
D6's `operator` branch, D7's triage-line instruction and D8's refusal way forward end an `operator` item at the orch with the instruction to put it to the operator, with no channel named, which the entry rules out at `full`.
A plan writer working from the Decisions alone builds the behaviour the entry rejects.
This review did not read how a run waiting on an approval is detected, how a hold stores its reason or which verb files a user note, so the fixer has those facts to find and record.
