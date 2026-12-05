---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/circling.go:185
    summary: "`continue --extra-round` records the segment's one grant before the continue's own checks run. A refused continue (an `--in-scope` id that names no decision finding, `ErrCirclingDecided`, or the cap check) leaves the grant with no continue. The refusal does not mention the grant, and a retry with `--extra-round` is told to hand the stop on."
    fix: "In `grantExtraRound` (internal/loomcli/circling.go:269), return \"\" without recording anything when `facts.GrantRound != 0 && facts.GrantRound == facts.Round && facts.Decision == \"\"`: the grant at this round stands, so a retried `--extra-round` goes on to the continue. Run this check before `arbiterstop.ExtraRoundOpen`, which refuses any held grant. In `circlingVerb`, remember whether this call recorded the grant. When `deps.record` or the cap check then refuses, append to the refusal: `the segment's extra round past the hard cap was granted at round N and stands; re-run \"lym loom circling continue <slug>\" without \"--extra-round\"`. Add a `TestCirclingVerb_Refusals` row: `extraRound: true`, `recordErr: shedadapters.ErrInScopeFinding`, open facts. It asserts the grant-stands text and `f.grants == 1`. That row's assertion replaces the table's blanket `f.grants != 0` check."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/shedarbiter/rulings.go#rulingPrecondition
    summary: "Rulings are admitted at any review escalation at `full`, whatever the cause and even while the task's scope is open. The Goal limits them to closed-scope decision findings, and D4 widens that only to an escalation at the hard cap whose segment holds a grant. `rulingPrecondition` checks neither `Deps.ScopeClosed` nor the cause nor the grant, and the stencil's `## Your rulings` section has no closed-scope gate either."
    fix: "In `rulingPrecondition`, use the facts it already reads. Refuse the rulings unless `c.deps.ScopeClosed(c.status.CurrentProducer)` returns true, and unless either `facts.Cause == shedadapters.EscalationDecision` or `facts.GrantRound != 0 && facts.GrantRound == facts.Round`. Name the reason in the returned text, as the table-verdict branch does. Call ScopeClosed only after the facts are found, since a batten stop has no facts reader. In contracts/stencils/loom/loom-template-arbiter.md:106, change `Where they are open, you rule at a decision escalation` to `Where they are open and the task's scope is closed, you rule at a decision escalation, or at a round whose extra round was granted,`. Add a `TestSeam_JudgeRulings` row with `f.scopeClosed` false whose resume with rulings is handed on with cause precondition. Set `f.scopeClosed = true` on the other rows. Unverified: that the existing rows pass once they set scopeClosed. The fixture field exists at call_test.go:311."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/loom/loom-template-arbiter.md:129
    summary: "When the extra round is open, the round still carries the Bouncer's operator decide step (`run no circling verb and skip the resume step`, from bouncer-fragment-decide-operator.md:4-6), written before any grant. The arbiter reads that brief and the parent notice while its own stencil tells it to run `circling continue --extra-round`, so its two inputs contradict each other."
    fix: "In loom-template-arbiter.md, under `## The extra round at the hard cap`, add a sentence after the `Where it is open` sentence. The sentence says the escalation brief's decide step and the parent notice name the round as the operator's alone because the Bouncer writes them before any grant, and that where the extra round is open you run the verb below in their place; their way forward stands only once you hand on."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/loom/loom-template-discussion.md:59
    summary: "The discussion and darn stencils read every `Decision for <slug>:` board note as the parent's decision that wins over the entry body or settles a point. The arbiter's ruling notes now carry the same title, so a later Discussion or darn would treat a ruling scoped to one review segment as a parent decision. That breaks D3's bound that the ruling changes no record decision."
    fix: "In loom-template-discussion.md:59, darn-template-write.md:50-60 and darn-fragment-make-change.md:39-48, add that a `Decision for` note whose body opens `The arbiter of run` is the arbiter's ruling for one review segment. It records how that segment closed and is not a parent decision. It never wins over the entry body or settles a point on its own. The phrase is the opening that `RulingNotes` writes at internal/shedarbiter/rulings.go:447."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomengine/arbiter.go#SettleEventDraft
    summary: "No test pins `SettleEventDraft` or `SettlementEventDraft`. A break that records an arbiter call under the strand's own name or with no `lym-settle` class, or that gives that class to a call that is not the arbiter's, would mis-attribute calls in the event record, and nothing would fail."
    fix: "Add a table test `TestSettlementEventDraft` to internal/loomengine/arbiter_test.go, a pure test. An arbiter restep (`shedrun.SettlerArbiter`, `shedrun.SettleRestep`) wants actor `arbiter` and class `lym-settle`. An arbiter spawn (`shedrun.SettleSpawn`) and a tackler restep each want an empty class. For `SettleEventDraft`, add a non-parallel test that names its reason, since it calls `t.Setenv(agentname.StrandNameEnv, ...)`, which `hubevents.ActorFromEnv` reads. An arbiter strand name wants actor `arbiter` and class `lym-settle`. A non-arbiter strand wants its own name and no class. Unverified: the exact arbiter strand-name form `IsArbiterStrand` accepts. Build it the way existing loomengine tests of `IsArbiterStrand` do."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/shedarbiter/call_test.go#TestSeam_JudgeRulings
    summary: "No test checks that two rulings get distinct note slugs. If the finding id or the round dropped out of the `noteSlug` key in `RulingNotes`, one ruling's board note would overwrite another's, and no test would fail."
    fix: "In `TestSeam_JudgeRulings`, make `rulingVerdict` carry a second ruling (`finding: D2`, `call: drop the retry`). Change the notes assertion to want two notes, and assert that `outcome.Notes[0].Slug != outcome.Notes[1].Slug`. Keep the second-`Judge` check that each slug repeats."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shedarbiter/rulings.go#extraRoundReading
    summary: "The `granted at round N, this round` reading ignores `facts.Decision`. A relaunched arbiter whose continue is already recorded is told the continue is still to be recorded. The verb then refuses with `ErrCirclingDecided`, and the stencil sends the arbiter to hand on where a resume was right."
    fix: "In `extraRoundReading`, when the grant is at this round and `facts.Decision != \"\"`, return `granted at round N, this round, and its continue is recorded: write the resume verdict`. In loom-template-arbiter.md, after the `Where it reads granted at this round` sentence, add that once the reading says the continue is recorded, you write the `resume` verdict and run no verb."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/arbiterstop/extraround.go#AwaitsOperator
    summary: "The grant's round is compared with the escalated round by number alone. The grant is carried into a new generation, and the Bouncer's clear path re-seeds that generation from round 1 (bouncer.go:541-546). So a later generation's round with the same number reads as granted at this round: `RuleBudget` reopens a spent continue, `AwaitsOperator` drops the mark, and `extraRoundReading` calls the grant fresh."
    fix: "Make `grantedHere` mean the grant was recorded at this round of this generation. Add the generation record's identity to `HardCapGrant` when `RecordHardCapGrant` writes it, and expose it on `EscalationFacts`. Compare both the round and that identity in `AwaitsOperator`, `RuleBudget` (budget.go:253) and `extraRoundReading`. Unverified: which field of the generation record (settlerecord.go:182 `readRecord[generationRecord]`) identifies a generation. If none does, record `At` and compare it with the escalation record's time instead."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shedadapters/capgrant.go:172
    summary: "A failed write or close after the `O_CREATE|O_EXCL` open leaves an empty or partial `hard-cap-grant.yaml`. Every later read then fails, so each `circling continue` on the segment is refused at the grant read until someone deletes the file by hand."
    fix: "In `RecordHardCapGrant`, when the write or the close fails, call `os.Remove(path)` before returning the wrapped error, so a retry finds no grant and can record it again."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/orch-role.md:165
    summary: "The orch role is stale in two places. It says an escalation the arbiter settled itself only records calls with `--by arbiter` and needs no action, and never mentions the ruling notes that D3 says the orch reads and can act on. At line 219 it says `circling continue` grants a round only below the hard cap, which no longer holds now that `--extra-round` continues past it."
    fix: "At orch-role.md:165-166, add that such a settle may also file `Decision for <slug>:` notes naming the arbiter as the one who ruled, which you read in the report and may act on. At orch-role.md:219-220, add that at full the arbiter may grant one extra round past the hard cap with `lym loom circling continue <slug> --extra-round`, once per segment per run."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomcli/drivewiring_test.go:147
    summary: "`TestLoomArbiterSeam_AwaitsOperator` has no row with an open extra round. If drivewiring.go:173 went back to reading the Bouncer's mark alone, every capped round at full would go straight to the operator, and no test would fail."
    fix: "Add a row to `TestLoomArbiterSeam_AwaitsOperator`. Its autonomy is full, and its facts carry the mark set, an open BLOCKING finding and `GrantRound` 0, so the row wants false. Unverified: the row shape of the table, which this review did not read past its start at line 147."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/sheddriver/drive_test.go:160
    summary: "The driver's loop over `outcome.Notes` is tested with one note only. A driver that filed just the first note would drop every ruling note after the deferred-findings note, and no test would fail."
    fix: "In `TestGoDriver_Settle`, make `withNote` set `outcome.Notes` to `budgetNote` followed by a second note. Update the `wantFiledNotes` lists at drive_test.go:631 and :640 to both notes in that order. The `slices.Equal` check at :1285 pins the order."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/shedadapters/circling_test.go:281
    summary: "The new `TestRecordInScopeContinue` row `AnotherCauseInASegmentHoldingAGrantIsAdmitted` duplicates the new `TestRecordCircling` row `RulingFindingsInScopeAtABudgetEscalationWhoseSegmentHoldsAGrant` (internal/loomcli/circling_test.go). `recordCircling` only passes its arguments to `RecordInScopeContinue`."
    fix: "Drop the row `AnotherCauseInASegmentHoldingAGrantIsAdmitted` at internal/shedadapters/circling_test.go:281, along with the `grant` field and its setup block if no other row uses them. The loomcli rows, which the D4 acceptance criterion asks for, keep both cases."
  - id: F14
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:72
    summary: "The change description's blast radius `arbiter` names less than the diff can break. `atHardCap`, the circling verb's cap check and `RecordInScopeContinue` now read the grant file for every review segment at every autonomy level, so a defect there breaks every review loop, not just the arbiter."
    fix: "In _lym/landing/summary.md, change the line to `**Blast radius:** loom`."
---

### [MEDIUM] `--extra-round` leaves a grant without a continue when the continue is refused

**Location:** internal/loomcli/circling.go:185

**Issue:** `circlingVerb` runs `grantExtraRound` (circling.go:186), which writes the grant before the cap check (circling.go:216-228) and before `deps.record` (circling.go:232-244). A wrong `--in-scope` id is refused with `ErrInScopeFinding` after the grant is on disk. The refusal names only the in-scope way forward. A retry with `--extra-round` then fails `ExtraRoundOpen`'s `GrantRound != 0` case (extraround.go), whose way forward is `hand the stop on`. So the arbiter's own extra round becomes a hand-on, while the grant it recorded still stands.

### [MEDIUM] Rulings are not limited to a closed scope, or to a decision cause or a granted round

**Location:** internal/shedarbiter/rulings.go#rulingPrecondition

**Issue:** The Goal reads "the arbiter rules closed-scope decision findings", and the `arbiter-ruling` row reads "after the scope closed" (stopclass/actions.go:283). `rulingPrecondition` checks only the table verdict and that the facts read. At an open scope, a ruling note can stand in place of the `lym loom decision add` record the stencil asks for there. A `circling`, `hard-cap` or `stalemate` escalation with no grant can also close on rulings. The stencil's `## Your rulings` (loom-template-arbiter.md:106) has no closed-scope gate either.

### [MEDIUM] The operator decide step in the brief contradicts the arbiter's extra-round instruction

**Location:** contracts/stencils/loom/loom-template-arbiter.md:129

**Issue:** `escalateRecording` picks bouncer-fragment-decide-operator for any round it marks as the operator's alone, before any grant exists. When `ExtraRoundOpen` leaves the round open, the stop goes to the arbiter. Its brief and the parent notice still say `run no circling verb and skip the resume step`, while the arbiter stencil tells it to run `circling continue --extra-round`.

### [MEDIUM] Arbiter ruling notes share the title other stencils read as a parent decision

**Location:** contracts/stencils/loom/loom-template-discussion.md:59

**Issue:** loom-template-discussion.md:59 says a `Decision for <slug>:` note "is a parent decision, which wins over the entry body". darn-template-write.md:54 lets such a note settle a point. `RulingNotes` gives every arbiter ruling that title (rulings.go:454), so a ruling scoped to one segment would read downstream as a parent decision.

### [MEDIUM] The arbiter actor and lym-settle class in the event drafts have no test

**Location:** internal/loomengine/arbiter.go#SettleEventDraft

**Issue:** The added entry asks that every call the arbiter takes names the arbiter as its actor in the event record. Both `SettleEventDraft` and `SettlementEventDraft` decide the actor and the class, and no test calls either.

### [MEDIUM] Nothing checks that two rulings get distinct note slugs

**Location:** internal/shedarbiter/call_test.go#TestSeam_JudgeRulings

**Issue:** The test carries one ruling and asserts only that its slug repeats across a second `Judge`. If the hash key in `RulingNotes` (rulings.go:453) dropped the finding id, two rulings would collide on one board note.

### [LOW] The `granted at this round` reading ignores a continue already recorded

**Location:** internal/shedarbiter/rulings.go#extraRoundReading

**Issue:** When the grant is at this round, the reading always says the continue is still to be recorded, even when `facts.Decision` already holds it. On a relaunch, the stencil then sends the arbiter into an `ErrCirclingDecided` refusal and a hand-on.

### [LOW] A carried grant matches a later generation's round of the same number

**Location:** internal/arbiterstop/extraround.go#AwaitsOperator

**Issue:** `grantedHere` and `RuleBudget` (budget.go:253) compare `GrantRound` with `Round` alone. `CarryRecords` carries the grant into a generation that the Bouncer's clear path re-seeds from round 1.

### [LOW] A failed grant write leaves a file every later read refuses

**Location:** internal/shedadapters/capgrant.go:172

**Issue:** The file is created with `O_EXCL`, and a write or close error then returns without removing it. `ReadHardCapGrant` rejects the empty file as `names round 0`, which blocks every later continue on the segment.

### [LOW] The orch role is stale on ruling notes and the extra round

**Location:** contracts/orchrole/orch-role.md:165

**Issue:** Lines 165-166 tell the orch to take no action on a settled escalation, and do not mention the ruling notes D3 says it reads. Lines 219-220 say a continue runs only below the hard cap.

### [LOW] No test covers the driver's awaits-operator fact with the extra round open

**Location:** internal/loomcli/drivewiring_test.go:147

**Issue:** The test has only the marked and decided rows, so nothing pins the switch at drivewiring.go:173 to `arbiterstop.AwaitsOperator`.

### [LOW] The driver's note loop is tested with one note only

**Location:** internal/sheddriver/drive_test.go:160

**Issue:** `withNote` sets a single note, so a loop that filed only the first note passes.

### [LOW] A new in-scope grant row duplicates the circling verb test

**Location:** internal/shedadapters/circling_test.go:281

**Issue:** `recordCircling` (internal/loomcli/circling.go:378-384) passes straight through to `RecordInScopeContinue`. So the new loomcli row and the new shedadapters row pin the same behaviour.

### [LOW] Blast radius understates what the diff can break

**Location:** _lym/landing/summary.md:72

**Issue:** The grant read is added to the Bouncer's `atHardCap` (bouncer.go:1421), which every review segment calls on every round, and to the circling verb's cap check. Both run whether an arbiter is involved or not.

## Rejected

- Harden-Bouncer's extra round takes the last reviewer and fixer model, because `hardenshed.Rotate` expands the lists only to `hard_max_bounces`. `burlerengine.RoundModels.Pick` documents that a round past the list takes the last entry, so the extra round still has a model and nothing breaks.
- A Bouncer mark set at `full` whose level later reads `halts` is now refused by `Eligibility`, where the arbiter judged it before. The Bouncer writes the mark only at full, so a level change mid-stop is an edge with no harm beyond a hand-on to the parent.
- The `GrantRound == 0 ||` clause in `RuleBudget` is redundant but harmless.
- The `archiveRunDir` doc comment still lists the carried records without the grant. That is a nit with no behaviour behind it, and the `CarryRecords` doc names the grant.
