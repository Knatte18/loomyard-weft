---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/shedarbiter/call.go#conclude
    summary: "A resume whose recorded budget decision the rules close is handed on, but the arbiter's accept or continue file stays pending on disk: the parent can record no decision of its own (the verb refuses with ErrCirclingDecided), and its routine `lym loom resume` applies the arbiter's accept, so at `false` (and for a green round under `unattended`) the arbiter's accept lands although D6 says the arbiter accepts a budget round only under `true`; that route also files no deferred-findings note."
    fix: "Withdraw the closed decision before handing on. In internal/shedadapters/circling.go add an exported `WithdrawCirclingDecision(runDir string, now func() time.Time) error` that archives the latest round's circling decision file through the package's `archiveStaleOutputs` (the same archive `retireContinue` in bouncer.go uses, but archiving only `circlingDecisionPath`, keeping the escalation record and parent notice so the round stays a pending escalation), and refuses a settled decision. Add a seam `WithdrawCirclingDecision func(producer string) error` to shedarbiter.Deps (wired in internal/loomcli/arbiter.go#arbiterDepsFor through loomrecipe.BouncerRunSubdir and loomengine.LoomReviewsDir, as the PendingCirclingDecision seam beside it is). In call.go#conclude, when resumePrecondition's problem comes from budgetPrecondition, call the seam before handOnWith and change budgetPrecondition's text in internal/shedarbiter/budget.go to say the recorded decision was withdrawn, so the parent records its own decision, instead of saying `lym loom resume` applies it. A withdraw that fails hands on with that failure named. Add a TestCall_VerdictOutcomes assertion that the decision file is gone after the closed-accept row, and drop the 'the recorded decision stands' clause from _lym/landing/summary.md's Design decisions."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-affected-set
    location: internal/loomcli/arbiter.go:40
    summary: "The `lym loom arbiter` verb, which the session driver runs as its arbiter command, settles through call.Settle() and prints arbiterEnvelopeFields without calling DeferredNote or filing a note, so an accept over deferred BLOCKING findings at a closed scope resumes on that driver route with no board note; the entry asks for one note for every deferred-findings accept at Code-Review and after."
    fix: "In internal/loomcli/arbiter.go#arbiterVerb, after call.Settle() returns a `resume` envelope, call call.DeferredNote(); on a non-nil note file it through boardNoteFiler(location.HubPath) (internal/loomcli/drivewiring.go) before printing the envelope, and on a filing error return output.Err naming the note slug and the way forward the Go driver's hand-back uses (file it with `lym board upsert` and kind note, then `lym loom resume`). arbiterVerb has no location today: pass the hub path in from its caller, which builds the deps through arbiterDepsFor (unverified: the caller's exact signature was not read). Add a loomcli test row for the verb that files the note."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/arbiterstop/budget.go#RuleBudget
    summary: "RuleBudget opens the accept when any BLOCKING finding is deferred (`len(facts.Deferred) == 0` is the only closing test), so budgetPrecondition lets an arbiter accept go on with only some open BLOCKING entries deferred, against D6's bound that the arbiter accepts only when every open BLOCKING finding was deferred."
    fix: "In RuleBudget's accept switch, close the accept with the reason 'fewer BLOCKING findings are deferred than BLOCKING ledger entries are open' when `len(facts.Deferred) < len(facts.OpenBlocking)`, a necessary condition Go can check with no key-to-finding map. Keep the existing case for no deferral. Update the RuleBudget doc comment, add a TestRuleBudget row with OpenBlocking [F1, F3] and one deferred finding wanting the accept closed, and change deferredBlockingRound in internal/shedarbiter/call_test.go if its counts stop matching (it has two open entries and two deferred findings, which still passes)."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/circling.go#preRun
    summary: "The unattended bound reads the level through hubgeom.Autonomy, which answers AutonomyOff on any failed read (internal/hubgeom/autonomy.go:72-74), so an unattended task whose level does not read loses the accept verb's refusal, gets the auto-accept over open BLOCKING entries on perches without blocking_escalates, and has the arbiter told `false`: the bound fails open."
    fix: "Read through hubgeom.AutonomyWithRefusal, which also returns whether the read succeeded. In internal/loomcli/circling.go#preRun make the autonomy seam return AutonomyUnattended when `read` is false, so the accept verb refuses with its unattended way forward. In internal/loomcli/wiring.go make Env.Unattended return true when `read` is false. Leave arbiterstop.NewReaders' Autonomy reader on hubgeom.Autonomy: a failed read there reads `false`, which closes the budget accept. Add a comment at each site saying the bound fails closed."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shedadapters/escalation.go#escalationHeader
    summary: "An escalation record written before this change, or by an older binary, carries neither `unreadable` nor `live_red` and reads as every input read with a green gate, so a pending budget escalation raised over an unread input or a red live gate reads clean to ReadEscalationFacts: RuleBudget can open the accept at `true`, and the unattended accept verb passes a round whose gate was red. escalateWith never rewrites an existing record."
    fix: "In escalationHeader make Unreadable and LiveRed `*bool` with no omitempty, and have writeEscalation always write both keys. In internal/shedadapters/escalationfacts.go#ReadEscalationFacts, when either key is absent (nil pointer), add 'the escalation record predates its input marks' to the unreadable list. Its Unreadable then closes both budget options and the unattended accept. Update readEscalationHeader's callers and requireEscalationState in bouncer_escalation_test.go to dereference, flip TestEscalation_StateRoundTrip's 'a mark that is not set leaves its key out' assertion to 'every record carries both keys', and add a TestReadEscalationFacts row for a record with neither key, wanting Unreadable set."
  - id: F6
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/loomcli/circling.go#unattendedAcceptHold
    summary: "Under `unattended` the accept verb drops open BLOCKING ledger entries of class decision at a decision escalation, so an unattended accept, the arbiter's included, passes a round whose ledger still holds those BLOCKING entries open, while the amended entry bounds that nothing lands a round with an open BLOCKING finding at any cause; no added entry licenses the exemption, which only the change description argues."
    fix: "Leave the code in place and defer this finding to the run's parent: the choice is the parent's, and the record takes no new entry once this review has begun. The two choices are: (a) accept the exemption, which the parent files as a board note for a new task recording the ruling; or (b) drop the class-decision filter in unattendedAcceptHold so every open BLOCKING entry holds the accept, and turn the TestCirclingVerb_Records row 'unattended accept of a decision escalation whose open BLOCKING findings are all decision-class' into a TestCirclingVerb_Refusals row."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger section calls the door `two-way`, but the diff changes the Bouncer escalation record's frontmatter (the new `unreadable` and `live_red` keys), which other lym binaries and drivers handed over read, so a binary on either side of the change reads the same record differently (F5)."
    fix: "In _lym/landing/summary.md's `## Merge danger` section change the line to `**Door:** one-way`."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/landingshed/fixaccept.go#FixReviewOpenFindings
    summary: "FixReviewOpenFindings, the only read between an unattended Finalize accept and landing open fix-review findings, has no test: neither its findings result nor its ErrNoFixReviewHalt on another halt is pinned."
    fix: "Add a table test in internal/landingshed (beside the tests of AcceptFixReview) that writes Finalize's attempt record through WriteFixerAttempts and asserts: a review-capped halt returns its Findings exactly, another halt returns ErrNoFixReviewHalt, and a missing record returns ReadFixerAttempts' error. Use tiergate.Require(t, 0)."
  - id: F9
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The blast radius `arbiter` names less than the diff can break: it also changes how every perch's Bouncer settles under `unattended`, the `lym loom circling accept` verb at every Bouncer row and at Finalize, and the Go driver's resume path."
    fix: "In _lym/landing/summary.md's `## Merge danger` section change the line to `**Blast radius:** loom`."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomcli/drivewiring.go#boardNoteFiler
    summary: "boardNoteFiler, the loom wiring of ArbiterSeam.FileNote, has no test: nothing pins the upsert as kind note, the same-slug rewrite its comment promises, or that the board accepts the derived slug."
    fix: "Add a loomcli test that builds a hub with hubforge, calls boardNoteFiler(hubPath) twice with one ArbiterNote slug and a changed body, then opens the board with boardengine.OpenHub and asserts one entry of that slug, kind note, with the second body. Its tier is the one the package's other board-writing tests use (unverified: which tier that is was not read)."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomcli/circling_test.go#TestCirclingVerb_Refusals
    summary: "Nothing covers the unattended refusal's error paths: an escalationFacts error that is not malformed, the malformed fall-through to record's refusal, and a fixReviewFindings error at Finalize, which must refuse without calling acceptFinalize. circlingFake declares factsErr and fixFindingsErr but no row sets them."
    fix: "Add three TestCirclingVerb_Refusals rows under AutonomyUnattended. The first sets factsErr to errors.New(\"boom\") and wants 're-run the verb'. The second sets factsErr wrapping shedadapters.ErrEscalationMalformed with recordErr the same, and wants the malformed way forward. The third, blocked at Finalize, sets fixFindingsErr to landingshed.ErrNoFixReviewHalt and wants the not-at-halt refusal, and asserts f.accepted stays empty."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/shedadapters/escalationfacts_test.go#TestReadEscalationFacts
    summary: "No row covers an earlier round's decision file that does not read, so nothing pins that budgetContinueSpent's error lands in Unreadable (which closes both budget options) rather than leaving ContinueSpent false."
    fix: "Add a TestReadEscalationFacts row: write round 1's review and a circling decision file of 'accept\\n' (no frontmatter), then an escalated round 2 through writeFactsRound; want found true, Round 2, and Unreadable holding 'circling decision'."
  - id: F13
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomcli/wiring.go#wire
    summary: "No test drives the production autonomy wiring (Env.Unattended in wire, NewReaders' Autonomy and EscalationFacts readers, the circling preRun readers), so a wrong slug or a dropped reader would read `false` and silently reopen the unattended auto-accept."
    fix: "Add an arbiterstop test that builds a hub fixture via hubforge with beam.autonomy set to unattended for the task. It asserts that NewReaders(location).AutonomyLevel() is AutonomyUnattended and that EscalationFacts at a non-Bouncer producer answers not found with a nil error (unverified: hubforge's way of setting a task's beam.autonomy was not read)."
  - id: F14
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shedadapters/bouncer.go#escalationState
    summary: "liveRedDetail reads the LiveRed seam, and escalationState reads it a second time when the record is written, so a first read that errs and a second that answers green leaves a brief saying the live report could not be read under a record marked neither unreadable nor red."
    fix: "Have liveRedDetail return the (red, err) pair it read beside its detail. Give escalateWith a state parameter, or a variant taking an escalationState, so the two liveRedDetail call sites in settleUndecided and softCapRule pass the state they read: unreadable when err is non-nil, liveRed when red. escalationState then reads the seam only for call sites that have not read it."
  - id: F15
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/sheddriver/drive.go#arbitrate
    summary: "When FileNote fails, the hand-back names only the note's slug and asks the parent to file it with `lym board upsert`, but gives neither its title nor its body, so the parent cannot file the note it is told to file."
    fix: "In the FileNote failure branch of arbitrate add the note's title and body to the driveHandBack Rules (a rule each, the body indented as a block), so the stop report carries what `lym board upsert` needs. Extend the TestGoDriver_Settle row 'an arbiter resume whose note cannot be filed …' to want the title and body in report 2."
  - id: F16
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shedadapters/escalationfacts.go#deferredBlockingFindings
    summary: "Fixer-report freshness compares file modification times, which a checkout or restore resets to the same moment, so a report left over from before the round's review was rewritten can read as current and list deferrals."
    fix: "site not found — the freshness check needs a content-based link between the fixer report and the review it answers, such as the review's hash or round attempt recorded in the fixer report's frontmatter. The fixer must find whether burlerengine's fixer report already records one (not read in this review). If it does, compare it to the review in place of the ModTime check; otherwise keep the ModTime check and name the checkout limit in the function's doc comment."
  - id: F17
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/orch-role.md:218
    summary: "The orch role still lists cause `budget` among review escalations that arrive without the arbiter's own hand-on and are faults, but budget escalations now reach the arbiter and arrive with its hand-on."
    fix: "In contracts/orchrole/orch-role.md, delete 'cause `budget`;' from the list of fault cases that opens 'The cases are:'."
  - id: F18
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/specs/shed-recipe-spec.md:122
    summary: "The recipe spec still says a budget escalation goes to the parent alone, and it describes the `blocking_escalates` behaviour and its verifier pass as belonging only to rows that set the key. The arbiter now settles budget escalations first, and under `unattended` every perch behaves as if the key were set."
    fix: "In contracts/specs/shed-recipe-spec.md, replace 'to the parent alone' (line 123) and 'to the run's parent, which accepts it or orders another round' (lines 129-130) with 'to the arbiter, which settles it by its budget rules or hands it on to the run's parent'. After the `blocking_escalates` paragraph add a sentence saying a run whose beam.autonomy is `unattended` settles every Bouncer row as if the key were set. Make the same addition to the comment line 2 of contracts/stencils/bouncer/bouncer-template-verify.md."
  - id: F19
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shedadapters/bouncer.go#blockingEscalationDetail
    summary: "The budget escalation detail, which is rendered into the brief the arbiter now reads, still says the open BLOCKING findings are ones 'which only the parent may accept'. That contradicts the arbiter's budget rules, which let it accept deferred findings under `true`. The detail in holdAcceptOverOpenEntries (bouncerdecision.go) says the same."
    fix: "In blockingEscalationDetail (internal/shedadapters/bouncer.go) and holdAcceptOverOpenEntries (internal/shedadapters/bouncerdecision.go), replace 'which only the parent may accept' with 'which no automatic accept passes'. Update any test that asserts the old wording (wantDetail 'BLOCKING findings open (hard)' still matches)."
  - id: F20
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/circling.go#circlingCmd
    summary: "The accept verb's help text says only that the hard cap never refuses it, and omits that under an unattended beam.autonomy it refuses a round with an open BLOCKING finding, a red live gate or an unread input, and a Finalize halt whose fix reviews left findings open."
    fix: "In circlingCmd's accept Long text, after 'The perch's hard cap never refuses it.', add: 'When the task's beam.autonomy is unattended it refuses a round that holds an open BLOCKING finding, a red live gate or an input that could not be read, and a Finalize halt whose fix reviews left findings open.' Wrap the added text to match the surrounding lines."
---

### [BLOCKING] A closed budget decision stays on disk, and the parent's resume lands it

**Location:** internal/shedarbiter/call.go#conclude, with budgetPrecondition in internal/shedarbiter/budget.go

**Issue:** The arbiter records its decision through `lym loom circling accept` or `continue` before it writes its verdict.
budgetPrecondition hands on when the budget rules close that decision.
The handed-on hand-on leaves the pending decision file in place, and its text says `lym loom resume` applies it.
Two things follow.
First, RecordCirclingDecision refuses any second decision for the round with ErrCirclingDecided, so the parent cannot record its own continue.
Second, the parent's routine resume makes the Bouncer's acceptRound pass the round on the arbiter's accept.
At `false`, D6 says the arbiter "accepts none", and its bound says "the arbiter accepts a `budget` round only under `true`".
Both fail on the ordinary hand-back route, and no deferred-findings note is filed there either.
Under `unattended` the accept verb's own refusal covers rounds with open BLOCKING findings, but not a green round, where RuleBudget still closes the arbiter's accept.

### [MEDIUM] The arbiter verb route files no deferred-findings note

**Location:** internal/loomcli/arbiter.go:40

**Issue:** Only shedarbiter's Seam.Judge, which the Go driver uses, attaches the note, and only the Go driver files it.
The `lym loom arbiter` verb also settles through call.Settle(), but never calls DeferredNote and prints no note.
Its envelope goes to the session driver (resume.go tells DriverGo seeds from the others).
So on that route an accept over deferred findings at a closed scope lands with no note.

### [MEDIUM] RuleBudget opens the accept with only some open BLOCKING findings deferred

**Location:** internal/arbiterstop/budget.go#RuleBudget

**Issue:** The accept closes over open BLOCKING entries only when no finding at all is deferred.
With two open entries and one deferred finding, the accept is open, and budgetPrecondition lets the resume go on.
The change description is right that ledger keys cannot be mapped to finding ids, but a count bound is still checkable.
Without one, D6's "every open BLOCKING finding was deferred" rests on the arbiter's own matching alone.

### [MEDIUM] The unattended bound fails open when the level does not read

**Location:** internal/loomcli/circling.go#preRun, and Env.Unattended in internal/loomcli/wiring.go

**Issue:** hubgeom.Autonomy reads a failed lookup as AutonomyOff, which is the right default for a level that grants freedom.
Here the level imposes a bound, so a failed read lifts it: the accept verb skips its refusal, and the Bouncer goes back to auto-accepting.

### [MEDIUM] Escalation records without the new marks read as clean

**Location:** internal/shedadapters/escalation.go#escalationHeader

**Issue:** `omitempty` bools cannot tell a record that predates the marks from one whose inputs read and whose gate was green.
A budget escalation pending across the upgrade therefore reads clean.
Because escalateWith never rewrites an existing record, that record stays clean.

### [MEDIUM] The decision-class exemption in the unattended accept is unrecorded

**Location:** internal/loomcli/circling.go#unattendedAcceptHold

**Issue:** The amended entry's bound has no class exemption.
The exemption may be sound, since a decision accept rules on those findings, but it is the parent's call.
The fixer leaves the code in place.

### [MEDIUM] The door is called two-way over a changed record format

**Location:** _lym/landing/summary.md

**Issue:** The escalation record is read across binaries, and the diff adds keys whose absence changes what a new binary concludes (F5).
Under the rubric, a two-way call over a changed record format is a finding.

### [MEDIUM] FixReviewOpenFindings has no test

**Location:** internal/landingshed/fixaccept.go#FixReviewOpenFindings

**Issue:** The loomcli tests fake this read, so a regression in it, such as returning findings for a halt that is not review-capped, would go unnoticed, and so would the unattended Finalize bound breaking.

### [LOW] The blast radius understates the change

**Location:** _lym/landing/summary.md

**Issue:** The diff touches the Bouncer at every perch, the accept verb and the driver, not the arbiter alone.

### [LOW] boardNoteFiler has no test

**Location:** internal/loomcli/drivewiring.go#boardNoteFiler

**Issue:** The rewrite-on-same-slug promise and the board's acceptance of the derived slug are unpinned.

### [LOW] The unattended refusal's error paths have no rows

**Location:** internal/loomcli/circling_test.go#TestCirclingVerb_Refusals

**Issue:** These are exactly the "refuse rather than fall through to an accept" cases the focus names.

### [LOW] An unreadable earlier decision file is not covered

**Location:** internal/shedadapters/escalationfacts_test.go#TestReadEscalationFacts

**Issue:** budgetContinueSpent's error path decides whether both options close.

### [LOW] The production autonomy wiring is not driven by a test

**Location:** internal/loomcli/wiring.go#wire

**Issue:** Every test of the bound fakes the level, so the production wiring that reads it is unpinned.

### [LOW] The live gate is read twice for one escalation

**Location:** internal/shedadapters/bouncer.go#escalationState

**Issue:** The brief and the record can disagree on whether the live state was read.

### [LOW] The failed-filing hand-back omits the note's content

**Location:** internal/sheddriver/drive.go#arbitrate

**Issue:** The way forward cannot be followed from the stop report alone.

### [LOW] Report freshness by modification time is fragile across checkouts

**Location:** internal/shedadapters/escalationfacts.go#deferredBlockingFindings

**Issue:** After a fresh checkout every file carries the same time, so the ModTime comparison no longer tells a stale report from a current one.

### [LOW] The orch role still treats a budget escalation as a fault

**Location:** contracts/orchrole/orch-role.md:218

**Issue:** The role's fault list no longer matches the budget route.

### [LOW] The recipe spec misstates where budget escalations go

**Location:** contracts/specs/shed-recipe-spec.md:122

**Issue:** The spec is stale on both the arbiter's new role and the unattended bound.

### [LOW] The Bouncer's budget detail contradicts the arbiter's rules

**Location:** internal/shedadapters/bouncer.go#blockingEscalationDetail

**Issue:** The brief the arbiter reads still tells it that only the parent may accept.

### [LOW] The accept verb's help omits the unattended refusal

**Location:** internal/loomcli/circling.go#circlingCmd

**Issue:** An operator reading `--help` is not told about the refusal.

## Rejected

- code-tests lens, the missing DeferredNote row where ScopeClosed errs: the branch is a one-line error pass-through that Seam.Judge returns unchanged, so a row would pin nothing a reader relies on.
- code-correctness lens F3, the closed decision left on disk: the same defect as F1, merged there.
- code-correctness lens F7, the decision-class exemption: the same defect as F6, merged there.
- code-correctness lens F6, the parent resuming after a failed filing: kept only as F15, the missing note content. Nothing can make a parent's resume file a note the hand-back already names, so F15 is the part of it a fix can address.

Focus entries driven to a verdict without a finding:

- Replay of a recorded accept, and a level switched mid-run: an accept recorded before the switch is applied by acceptRound without the unattended check. That accept passed the verb's check at the level in force when it was recorded, so this is not a defect.
- Round numbering across generations: a new generation archives the run directory, so budgetContinueSpent counts per segment.
- The verifier pass closing entries: it runs before the record is written, and its resolved entries leave OpenBlocking.
- Env.Unattended reaches every production site that builds a Bouncer: loomcli wire is the one loom Env, batten has no Bouncer, and landingdeps builds a gate only.
- Both `Loosened-Check:` trailers name real tests with a measured cause.
