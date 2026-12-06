---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: contracts/stencils/loom/loom-rubric-code-review.md:22
    summary: The Code-Review rubric never names the record's Rulings section and calls every section but the Goal and the added entries the writer's own claim, so a reviewer re-raises a finding a ruling settled, against the operator decision that reviewers read rulings there.
    fix: "In contracts/stencils/loom/loom-rubric-code-review.md, after the decision-record bullet at line 22-23 (and in the plan bullet above it), add one sentence: the record's `## Rulings` section holds the calls the parent, the operator or the arbiter made on the run once its scope closed; a finding a ruling settles, such as a change it keeps or a gap it accepts, is not raised again unless the diff changed the code the ruling names, and a ruling never widens the scope. Keep the existing sentence that the record's other sections are the writer's own claim, and state that the Rulings section is not one of them."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/shedadapters/bouncerdecision.go:340
    summary: The closed-scope escalation brief's answerRoute still tells the parent to file every other call as a board note for a new task, contradicting the same escalation's notice and reason, which now name `lym loom decision rule`.
    fix: "In answerRoute (internal/shedadapters/bouncerdecision.go:340), replace the line \"File every other call as a board note for a new task with `lym board upsert` and kind note.\" with \"Record every other call on the run with `lym loom decision rule <slug> --by parent`, and file only work the run does not do as a board note in the task's project.\", rendering the slug from b.cfg.Slug as the lines above it do. Update its doc comment at lines 328-329 the same way. Update any test assertion in internal/shedadapters that pins the old brief text."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/parentreview.go:158
    summary: parentReviewWayDecision and the `parent-review answer` help still route a closed-scope call to a board note for a new task, while role-code-review.md as changed says to record it with `lym loom decision rule`.
    fix: "In internal/loomcli/parentreview.go, change the way forward at line 158 so its closed-scope clause reads: once the task's scope is closed, as from Code-Review on, record it instead as a ruling with \"lym loom decision rule <slug> --by parent\", and file only work the run does not do as a board note in the task's project. Change the help text at lines 366-369 to the same route. Update any test in internal/loomcli that asserts the old text."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/loomcli/decision.go:1491
    summary: "`decision replace` guards the record's carry-over blocks but not its ruling blocks; replace is open again at Finalize (loomrecipe.InClosedScope answers false there), so a replace can drop or edit rulings before the landing reads them, although the spec says a writer never edits or removes a block."
    fix: "Add CheckRulingsKept(prior, next []byte) []Finding to internal/discussionparser/rulings.go, mirroring CheckCarryOversKept: it reports each ruling block of prior that next drops or changes, comparing the blocks scanRulingBlocks finds. In decisionReplaceVerb, beside the CheckCarryOversKept call at internal/loomcli/decision.go:1491, refuse a --from file that fails it, with a new replaceWayRulings way forward: re-read the record, copy every block of its \"## Rulings\" section into the --from file unchanged, then re-run \"lym loom decision replace\"; the record is unchanged. Add one row to the existing replace refusal test that drops a ruling block."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/arbiter.go:49
    summary: No test drives the ruling path of `lym loom arbiter` (arbiterVerb), so a break that skips SettleRulings, and so drops a run's rulings from its record, or misorders the filed notes, goes uncaught.
    fix: "Add a row to the existing arbiterVerb table test in internal/loomcli/arbiter_test.go whose verdict is a resume carrying one ruling with a follow_up, with Deps.RecordRulings set to a recorder fake. Assert the recorded ruling's Finding and Call, and that fileNote receives the follow-up note (InTaskProject true, its labels). Add a second row whose RecordRulings returns an error and assert a non-zero exit naming arbiterHandBackWayForward and no note filed."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/role-landing-halts.md:29
    summary: For a Parent-Align stop after a Code-Review round, role-landing-halts.md and the escalation way forward in internal/landingshed/fixerrun.go:487 still file the call as a board note for a new task instead of recording it with `lym loom decision rule`.
    fix: "In contracts/orchrole/role-landing-halts.md:29, replace \"file the call as a board note for a new task with `lym board upsert` and kind note, then resume\" with \"record the call as a ruling with `lym loom decision rule <slug> --by parent`, file only work the run does not do as a board note in the task's project, then resume\". In internal/landingshed/fixerrun.go:487, change the closed-scope clause of wayForward the same way. Update any landingshed test asserting the old text."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/doc.go:67
    summary: The loomcli package doc, the scopeClosedRefusal comment and docs/overview.md still say a closed-scope call becomes a board note for a new task, and the overview's list of decision-lock holders omits `decision rule` and the arbiter's ruling recorder.
    fix: "In internal/loomcli/doc.go:67, say the closed-scope refusal names `decision rule` for a call on how the run goes on and a note in the task's project for outside work; name `decision rule` beside the decision verbs in the caller-rule paragraph near line 52. In internal/loomcli/decision.go:415, change the scopeClosedRefusal comment's last clause to say a later call becomes a ruling. In docs/overview.md:1458 make the same change, and at docs/overview.md:1476 add `rule` and the arbiter's ruling writer to the holders of the per-run decision lock."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/ruling.go:110
    summary: The open-scope refusal of `decision rule` always says the run stands before its first Code-Review round, which is false at Finalize, where InClosedScope answers false, and prints an empty row when the run has no status file.
    fix: "In decisionRuleVerb (internal/loomcli/ruling.go:110), drop the claim about where the run stands: say \"the run stands at %s, where the task's scope is open\" with cmp.Or(currentRow, \"no row\") as scopeClosedRefusal in decision.go does, keeping decisionWayRuleOpenScope. Update the OpenScopeIsRefused row's wantErr in ruling_test.go to the new text."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/ruling.go:121
    summary: A WriteRuling refusal other than a missing record, such as a malformed Rulings marker set, gets decisionWayFabricCommit, which tells the caller to commit a record that was never written.
    fix: "In decisionRuleVerb, keep the error from WriteRuling apart from the error of deps.commit: have writeRulings wrap a write error and a commit error differently (for example return the commit error wrapped by a sentinel errRulingCommit), and answer a write error with a way forward that says nothing was written and names restoring the record's Rulings section from the committed copy, as decision.go's restore way forward does; keep decisionWayFabricCommit for the commit error alone."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomengine/arbiter.go:261
    summary: ReadArbiterVerdict accepts a blank label and a type label in a follow-up's labels, so boardNoteFiler files a note with two type labels or a blank one, which the board refuses after the rulings are already committed.
    fix: "In ReadArbiterVerdict (internal/loomengine/arbiter.go:261), also refuse a follow-up whose labels hold an empty or blank entry, or one of the board's type labels, naming the ruling's number and that labels are module labels only. Take the type-label set from the board module's own declaration rather than a literal; unverified: which loomengine-importable symbol declares the board's type labels. Add one row to TestReadArbiterVerdict with labels [enhancement]."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/loomcli/ruling_test.go:61
    summary: TestDecisionRuleVerb asserts the whole rendered landing section, including its static lead sentence on the calls made once the scope closed, which only a human reads in the landing commit and pull request.
    fix: "In internal/loomcli/ruling_test.go, replace the exact-equality check of rulingsSection's output with checks that it opens with \"## Rulings\" and holds the line \"- Ruled by parent on 2026-03-03, on finding D2: keep the guard\". Unverified: that the narrowed check still fails once rulingsSection drops the ruling's line."
  - id: F12
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: contracts/orchrole/orch-role.md:249
    summary: "The operator decision ends \"no `Decision for <slug>:` note is filed by anyone\"; the diff keeps the pre-record route (orch-role.md:249 with orchengine.DecisionNoteTitle, read by darn-template-write.md:50 and loom-template-discussion.md:59), which the change description defends as no closed-scope call."
    fix: "Leave the code in place and defer to the run's parent, who chooses: accept the narrow reading, that the clause covers closed-scope calls only and pre-record parent decisions keep their Decision-for notes; or rule that no Decision-for note is filed at all, which asks for a new route for pre-record decisions and is filed as a board note for a new task, since the record takes no correction once this review has begun."
  - id: F13
    severity: NIT
    class: scope
    origin: lens:code-scope
    location: internal/loomcli/landingdeps.go:284
    summary: The diff rewords the RecordLanding comment, a change no goal point asks for and no other change forces.
    fix: "Restore the two base lines of the comment at internal/loomcli/landingdeps.go:284: \"// RecordLanding records the landing commit in the prime's scratch for the batten run of this worktree's slug.\" and \"// The run's dobby reads it there.\""
  - id: F14
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/ruling.go:114
    summary: rulingID hashes the untrimmed --finding while the stored Finding is trimmed, so a repeat call that differs only in whitespace around --finding writes a second block instead of rewriting the first.
    fix: "In decisionRuleVerb, trim in.finding once into a local before building the Ruling, and pass that local both to rulingID and to the Ruling's Finding field."
  - id: F15
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/shedarbiter/rulings.go:133
    summary: Two rulings on one finding in one verdict share one ruling ID and one follow-up slug, so the second silently replaces the first block and note.
    fix: "In ReadArbiterVerdict (internal/loomengine/arbiter.go), refuse a verdict whose rulings name the same finding twice, naming both ruling numbers, so SettleRulings never derives a shared ID. Add one row to TestReadArbiterVerdict."
  - id: F16
    severity: NIT
    class: consistency
    origin: lens:code-tests
    location: internal/loomcli/ruling_test.go:68
    summary: The NoRulingRendersNoSection subtest stands outside the TestDecisionRuleVerb table, which already reads rulingsSection on each row.
    fix: "In internal/loomcli/ruling_test.go, drop the NoRulingRendersNoSection subtest and, in the refusal branch of the table loop, assert that rulingsSection(f.path)() answers \"\" and nil, since a refused call leaves a record with no ruling."
---

### [MEDIUM] The Code-Review rubric does not tell reviewers how to read rulings

**Location:** `contracts/stencils/loom/loom-rubric-code-review.md:22`
**Issue:** The operator decision says the run's agents and reviewers read a ruling in the record.
The rubric names the Goal and the `Added after Discussion` entries as the measuring stick, calls the record's other sections the writer's own claim, and never mentions `## Rulings`.
The arbiter template dropped its line warning that a re-run reviewer "raises the same finding again", so nothing now stops a reviewer from re-raising a finding a ruling settled.
I found this in my own holistic pass too.

### [MEDIUM] The escalation brief still names a board note for a new task

**Location:** `internal/shedadapters/bouncerdecision.go:340`
**Issue:** On a closed scope, `answerRoute` tells the parent "File every other call as a board note for a new task with `lym board upsert` and kind note."
The notice and reason of the same escalation (`bouncer.go:1918-1947`) now name `lym loom decision rule`, so the brief contradicts them and keeps the no-work note route that the operator decision removes.

### [MEDIUM] The parent-review way forward still names a board note for a new task

**Location:** `internal/loomcli/parentreview.go:158`
**Issue:** `parentReviewWayDecision` and the `parent-review answer` help (lines 366-369) send a call made once the scope closed to "a board note for a new task".
`role-code-review.md`, as the diff leaves it, routes the same call through `lym loom decision rule`.

### [MEDIUM] `decision replace` can drop rulings at Finalize

**Location:** `internal/loomcli/decision.go:1491`
**Issue:** `loomrecipe.InClosedScope` answers false at or past Finalize (`scopeline.go:39-41`), so `decision replace` is accepted there.
Replace refuses a `--from` file that changes carry-over blocks (`CheckCarryOversKept`) but has no matching guard for ruling blocks.
A replace at Finalize can therefore drop or rewrite rulings, and the landing's `## Rulings` section is read after it.
The discussion spec says a writer never edits or removes a block.

### [MEDIUM] No test drives the arbiter verb's ruling path

**Location:** `internal/loomcli/arbiter.go:49`
**Issue:** `TestSeam_JudgeRulings` covers the driver seam's call of `SettleRulings`.
The `lym loom arbiter` verb calls it separately, and no row of its test carries rulings or sets `RecordRulings`.
If that call were dropped, a run's rulings would be lost from its record and no test would fail.

### [LOW] The Parent-Align halt texts keep the old closed-scope route

**Location:** `contracts/orchrole/role-landing-halts.md:29`
**Issue:** For a Parent-Align stop after a Code-Review round, the role file and `fixerrun.go:487` both say to file the call as a board note for a new task.
The operator decision routes the parent's closed-scope calls through a ruling.

### [LOW] The package doc and overview keep the old closed-scope route

**Location:** `internal/loomcli/doc.go:67`
**Issue:** `doc.go:67`, the `scopeClosedRefusal` comment (`decision.go:415`) and `docs/overview.md:1458` still say the refusal names a board note for a new task.
`docs/overview.md:1476` lists the decision-lock holders without the two new writers.

### [LOW] The open-scope refusal of `decision rule` misstates where the run stands

**Location:** `internal/loomcli/ruling.go:110`
**Issue:** At Finalize the scope reads as open, yet the refusal says the run stands "before its first Code-Review round".
With no status file it prints "the run stands at , before…".

### [LOW] A refused ruling write names the commit way forward

**Location:** `internal/loomcli/ruling.go:121`
**Issue:** Every `writeRulings` error except a missing record gets `decisionWayFabricCommit`.
A write refused before any byte changed, such as a malformed marker set, then tells the caller to commit a record that holds nothing new.

### [LOW] The verdict reader accepts type labels in a follow-up

**Location:** `internal/loomengine/arbiter.go:261`
**Issue:** The new check needs at least one label but accepts a blank one or a type label.
`boardNoteFiler` prepends `enhancement`, so such a verdict gives a note the board refuses, after the rulings are committed.
The verdict file is the arbiter agent's output, a trust boundary, so the reader is where to refuse it.

### [LOW] A test pins the landing section's static wording

**Location:** `internal/loomcli/ruling_test.go:61`
**Issue:** The test asserts the full rendered landing section, including its fixed lead sentence, which only a human reads.

### [LOW] Whether pre-record Decision-for notes may stay is the parent's call

**Location:** `contracts/orchrole/orch-role.md:249`
**Issue:** Read alone, the operator's clause "no `Decision for <slug>:` note is filed by anyone" also covers the pre-record route the diff keeps.
The clause sits in the bullet about closed-scope calls, and the change description gives a reason, so the narrow reading is plausible, but only the parent can confirm it.

### [NIT] Unrequested rewording of the RecordLanding comment

**Location:** `internal/loomcli/landingdeps.go:284`
**Issue:** The diff rewrites a comment that no goal point and no traced change touches.

### [NIT] The ruling ID is hashed from the untrimmed finding

**Location:** `internal/loomcli/ruling.go:114`
**Issue:** `rulingID(in.by, in.finding, call)` uses the raw flag, while `Finding` is stored trimmed, so whitespace differences break the rewrite contract the help text states.

### [NIT] Duplicate rulings on one finding overwrite each other silently

**Location:** `internal/shedarbiter/rulings.go:133`
**Issue:** The ID and the follow-up slug come from the slug, row, round and finding, so a verdict that rules one finding twice keeps only the last block and note, with no refusal.

### [NIT] A stand-alone subtest the table could hold

**Location:** `internal/loomcli/ruling_test.go:68`
**Issue:** `NoRulingRendersNoSection` checks what the table's refusal rows can check on their own record.

## Rejected

- Correctness F3, that a failed commit in `writeRulings` leaves written blocks uncommitted: this is the same contract as `writeCarryOverLocked` (`wiring.go:604-616`). A re-Judge rewrites the same IDs, and `StageAndCommit` commits an unchanged record as a no-op. A later commit that sweeps the blocks in lands correct content, so no record is left wrong.
