---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/shedadapters/bouncer.go#renderEscalation
    summary: "A round marked awaits_operator still gets a brief whose decide step says the segment can only be accepted and offers `lym loom circling accept` as its one option, the verb full autonomy refuses there"
    fix: "In renderEscalation, when awaitsOperator is set, pick a new decide fragment contracts/stencils/bouncer/bouncer-fragment-decide-operator.md in place of bouncer-fragment-decide-capped. Its text says the round is at or past the hard cap and holds what no accept passes at full autonomy, so the fork runs no circling verb and reports back to its parent session, which relays the operator's two ways forward named in the cause detail. For cause decision the cause_detail's decide_verbs (decideVerbs in internal/shedadapters/bouncerdecision.go) also offers accept alone at the hard cap: decideVerbs runs inside renderDecisionDetail before escalateRecording computes the mark, so either compute awaitsOperator (it needs only atHardCap, FullAutonomy, the state marks and the ledger) before the decision detail is rendered and pass it to decideVerbs, which then renders the same no-verb line, or render decide_verbs without the accept line at the hard cap when FullAutonomy answers true and the ledger holds an open BLOCKING entry. Add an assertion to the new TestBouncer_AutoAccept awaits-operator row that the brief file does not contain \"can only be accepted\". Unverified: whether stencilstore needs the new fragment registered beyond the file being present; check how bouncer-fragment-decide-capped is found."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shedadapters/bouncer.go#operatorSettles
    summary: In an amendment whose allowance clamps the cap, the operator's way forward to raise the perch's hard cap and continue loops, since atHardCap still uses AmendAllowance+1 and settleUnconverged retires the continue and re-escalates
    fix: "In operatorSettles (or its callers), when b.amendment() reports an amendment and AmendAllowance+1 is the binding cap (HardCap is 0 or AmendAllowance+1 < HardCap), name the run-wide amendment allowance key in place of the perch's hard cap: render it with configengine.KeyName from named constants (reviewbudget.RunAmendKey is \"review.amend_max_bounces\" under module loom), saying to raise it and run continue. Add a TestBouncer_AutoAccept row with an amendment record whose allowance clamps the cap that asserts the Reason names loom.review.amend_max_bounces. Unverified: that shedadapters may import reviewbudget without breaking an import rule; if not, add the key name to BouncerConfig from its wiring."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/shedadapters/bouncer_escalation_test.go#TestBouncer_AutoAccept
    summary: The awaitsOperator branches for an unreadable input, a red live gate and an unreadable ledger have no test row, so removing any of them fails nothing
    fix: Add rows to the TestBouncer_AutoAccept table at hardCap 2 with fullAutonomy answering true and no open BLOCKING ledger entry, one with liveRed answering true, one with liveRed erring, and one with an unparseable ledger, each wanting wantAwaitsOperator true and the matching wantLiveRed or wantUnreadable mark. Add one row at the hard cap under full autonomy with a clean ledger and a green live gate that settles without the mark.
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shedadapters/bouncer.go#awaitsOperator
    summary: The mark checks fewer unreadable inputs than the accept refusal does; an unreadable review or earlier decision file leaves a hard-cap round under full autonomy unmarked while accept is refused, the original dead end
    fix: In awaitsOperator, also return true when deferredBlockingFindings(b.cfg.RunDir, round) or budgetContinueSpent(b.cfg.RunDir, round) returns an error, the reads ReadEscalationFacts folds into Unreadable for the accept refusal.
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shedadapters/bouncer.go#operatorSettles
    summary: "With a beam.autonomy level that does not read, the Bouncer marks the round (FullAutonomy fails closed) but the driver reads the level as off and never reads the mark, while the text says the cause is that the level is full"
    fix: "Make operatorSettles say the round holds what no accept passes while the autonomy key is full or cannot be read, and make its first way forward set the key readable at a level other than full, matching the accept verb's own refusal text in internal/loomcli/circling.go. Leave the driver's level read as is: at level off the stop reaches the orch, which asks the operator."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shedadapters/bouncer.go#noticeWayForward
    summary: The closed-scope parent notice and Reason still say no decision enters the record and file each call as a board note, contradicting the bug-entry exception the brief now names
    fix: "In noticeWayForward's two closed-scope cases, replace \"so no decision enters the record\" with wording that says only a bug entry's No test seam or No bug fixed entry is still recorded with lym loom decision add <slug> --by parent, rendered from gateslot.NoTestSeamTitle and gateslot.NoBugFixedTitle, and say every other call is filed as a board note. In escalationReason's closed-scope recordAnswer, say the same."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/loom/loom-template-arbiter.md:75
    summary: The arbiter stencil and orch-role.md:293 still state that lym loom decision add refuses outright once the scope is closed, without the bug-entry exception the verb still takes
    fix: "At contracts/stencils/loom/loom-template-arbiter.md:75 and contracts/orchrole/orch-role.md:293, add that a bug entry's No test seam or No bug fixed entry is still recorded with lym loom decision add after the scope closes, and keep the board-note or hand-on route for every other call."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md
    summary: The blast radius loom names less than the diff can break; arbitrate in sheddriver is shared with batten's driver, which wires an arbiter, so batten hand-backs change too
    fix: "In the ## Merge danger section, change the **Blast radius:** line to shed, and in ## What changes note that the arbiter-failure question also reaches the parent of a batten run."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomcli/drivewiring_test.go
    summary: The new loomArbiterSeam.AwaitsOperator closure has no test; its nil EscalationFacts guard and its Decision gate, which clears the mark once a decision is recorded, are unpinned
    fix: Add a table test beside the PendingEscalation one at drivewiring_test.go:138 that builds loomArbiterSeam with arbiterstop.Readers{EscalationFacts:...} answering a marked undecided round (want true), a marked round with a recorded decision (want false), found false (want false) and a nil EscalationFacts (want false).
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/sheddriver/stopidentity_test.go#TestGoDriver_RestartKeepsARecordedEscalationClass
    summary: ensureTracked now keeps a recorded operator-step class, but the restart test seeds only ClassReviewEscalation, so dropping the new case fails nothing
    fix: Turn the restart test into a table over the kept classes, adding a row that seeds stopclass.ClassOperatorStep and wants it kept on a hand-back of a failure at the same stop key.
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/sheddriver/drive_test.go
    summary: "The arbiter-refusal row asserts two notices and the question in the stop report, but not that the second notice sent carries the question beside the relayed one"
    fix: "In the TestGoDriver_Settle row \"an arbiter off refusal at an awaiting stop with a notice relays it and tells the parent the arbiter did not judge the stop\", assert the sent notices: the first is the relayed \"review is ready\" notice and the second contains \"The arbiter did not judge this stop (arbiter: arbiter_max_spawns: 0 turns the arbiter off)\". Unverified: which field of the row's fake records the sent notice text; use the one wantNotifies counts."
  - id: F12
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/sheddriver/drive.go#arbitrate
    summary: The question embeds the arbiter error whose text ends with a way forward telling the reader to report the stop to the run's parent, which is the question's own reader
    fix: "Keep the question's text and the Rules entry as they are, but end the question with the way forward meant for the parent, for example: decide it yourself, run `lym loom status <run-id>` to see the stop, and report the choice in the stop report; or strip a trailing \"; way forward: ...\" clause from err's text before embedding it in the question only."
---

### [BLOCKING] The brief of a marked round still offers accept as its one option

**Location:** internal/shedadapters/bouncer.go#renderEscalation

**Issue:** `renderEscalation` picks `bouncer-fragment-decide-capped` on `atHardCap` alone.
That fragment tells the fork that "the segment can only be accepted" and gives `lym loom circling accept` as the one option.
For cause `decision`, `decideVerbs` likewise offers only accept at the hard cap.
On a round the Bouncer marked as the operator's, the brief therefore hands the orch's fork the verb full autonomy refuses.
That is the dead end of the board entry's second section, which asks that the texts never offer an accept the orch cannot run.
The brief also contradicts the operator text the same change appends to its cause detail, and the new doc comment's claim that the brief names the operator's ways forward instead of an accept.

### [MEDIUM] The way forward of raising the hard cap fails in an amendment

**Location:** internal/shedadapters/bouncer.go#operatorSettles

**Issue:** `atHardCap` clamps the cap to `AmendAllowance + 1`, and to `HardCap` when that is lower.
Raising the perch's hard cap does not move that clamp.
The continue verb checks only the perch cap, so it passes.
`settleUnconverged` then retires the continue and re-escalates with cause hard-cap, so the operator loops.

### [MEDIUM] The awaitsOperator branches beyond an open BLOCKING entry are untested

**Location:** internal/shedadapters/bouncer_escalation_test.go#TestBouncer_AutoAccept

**Issue:** The only row that wants the mark uses an open BLOCKING ledger entry.
Three conditions have no row: an unreadable input, a red live gate and an unreadable ledger.
These are the other causes the accept verb refuses on.

### [LOW] The mark misses unreadable inputs the accept refusal counts

**Location:** internal/shedadapters/bouncer.go#awaitsOperator

**Issue:** `ReadEscalationFacts.Unreadable` also counts an unreadable review or fixer report and an unreadable earlier decision.
`awaitsOperator` checks only the state marks and the ledger.

### [LOW] An unreadable autonomy level is named as full

**Location:** internal/shedadapters/bouncer.go#operatorSettles

**Issue:** `FullAutonomy` counts a failed read as full.
The driver's `hubgeom.Autonomy` reads a failure as off, so it skips the mark.
The text then tells the operator the level is full, when the level does not read.

### [LOW] The closed-scope notice and Reason deny the bug-entry exception

**Location:** internal/shedadapters/bouncer.go#noticeWayForward

**Issue:** The notice still says "no decision enters the record" and sends every call to a board note.
The Reason's closed-scope clause says the same.
The brief now says a bug entry's two titles are still recorded.

### [LOW] The arbiter stencil and orch role state the verb refuses outright

**Location:** contracts/stencils/loom/loom-template-arbiter.md:75

**Issue:** Both texts say `lym loom decision add` refuses once the scope is closed, with no bug-entry exception.
The second is `contracts/orchrole/orch-role.md:293`.

### [LOW] The blast radius leaves out batten

**Location:** _lym/landing/summary.md

**Issue:** `arbitrate` belongs to the shared driver, and `internal/battencli/drive.go` runs it with an arbiter.
Batten's hand-backs after an arbiter failure therefore gain the question notice too.

### [LOW] loomArbiterSeam.AwaitsOperator is untested

**Location:** internal/loomcli/drivewiring_test.go

**Issue:** The existing tests cover only `JudgesFirst` and `PendingEscalation`.
The closure's `Decision == ""` gate and its nil guard are unpinned.

### [LOW] Keeping a recorded operator-step class is untested

**Location:** internal/sheddriver/stopidentity_test.go#TestGoDriver_RestartKeepsARecordedEscalationClass

**Issue:** The restart test seeds only `ClassReviewEscalation`, so removing `ClassOperatorStep` from `ensureTracked`'s case list fails nothing.

### [LOW] The question notice's content is not asserted

**Location:** internal/sheddriver/drive_test.go

**Issue:** The row counts two notices and checks the question in the stop report.
Nothing checks that the second notice carries the question.

### [NIT] The question repeats a way forward addressed to its own reader

**Location:** internal/sheddriver/drive.go#arbitrate

**Issue:** The embedded error ends with `arbiterstop.HandBackWayForward`, which tells the reader to report the stop to the run's parent.
The question's reader is that parent.

## Rejected

- No scope finding: every hunk traces to the amended entry's sections or the added entry, and section 3 rightly takes no code change (code-scope lens).
- The summary's claim on refused `--in-scope`: `TestRecordInScopeContinue`'s `AFindingOfAnotherClassIsRefused` row names a BLOCKING design finding and asserts no decision file, so the claim holds.
- Arbiter question while an untracked arbiter may still run (code-correctness 5): the embedded error already names that stopping the strand failed, and this hand-back path is unchanged apart from the question.
- Untested `escalationReason` decision-cause splice under the mark (code-tests): the splice is the existing `recordAnswer` clause, which other rows already cover, and the operator branch is pinned by the budget row.
- Untested `facts()` error path for the AwaitsOperator seam (code-tests): it logs and reads false, the fail-safe that sends the stop to the arbiter as before this change; a row adds little over F9.
- The role-autonomy.md closed-scope line (code-affected-set 3): it routes design choices, which a bug entry's two titles are not.
- Merge door `two-way`: the new `awaits_operator` key is written only when set and older binaries unmarshal the frontmatter without strict mode. The operator-step class on a stop record is one an older driver re-classifies. Nothing is pushed or deleted.
