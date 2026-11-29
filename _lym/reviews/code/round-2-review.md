---
verdict: APPROVED
findings:
  - id: F1
    carries: F6
    severity: MEDIUM
    class: design
    location: internal/loomcli/circling.go#unattendedAcceptHold
    summary: "Under `unattended` the accept verb still leaves out open BLOCKING ledger entries of class decision at a decision escalation, so an unattended accept, the arbiter's included, passes a round whose ledger holds those BLOCKING entries open. D6's bound reads: under `unattended` nothing lands a round with an open BLOCKING finding, neither the Bouncer, nor the arbiter at any cause. The parent ruled this in scope, and the round-1 fixes left the filter in place."
    fix: "In internal/loomcli/circling.go#unattendedAcceptHold delete the `if facts.Cause == shedadapters.EscalationDecision { open = slices.DeleteFunc(...) }` block and test `facts.OpenBlocking` directly, so every open BLOCKING entry holds an unattended accept. Drop the sentence about class-decision entries from the doc comments of unattendedAcceptHold and circlingVerb, from the package comment at the top of circling.go if it states it, and from the accept verb's Long help text (`At a decision escalation an open BLOCKING finding of class decision does not count.`). In internal/loomcli/circling_test.go move the TestCirclingVerb_Records row `unattended accept of a decision escalation whose open BLOCKING findings are all decision-class` into TestCirclingVerb_Refusals, wanting `open BLOCKING findings (f1, f2)`, `beam.autonomy` and `lym loom circling continue task-a`; change the refusal row `unattended accept of a decision escalation that also holds a non-decision BLOCKING finding` to want `open BLOCKING findings (f1, f2)`. With that, `EscalationFacts.OpenBlockingDecisions` has no production reader left (its only one is the deleted block): delete the field and the loop that fills it in internal/shedadapters/escalationfacts.go#ReadEscalationFacts, and drop it from `standard` and the ledger rows in internal/shedadapters/escalationfacts_test.go#TestReadEscalationFacts and from the circling_test.go fixtures. In _lym/landing/summary.md delete the `Design decisions` sentence `At a decision escalation, open BLOCKING entries of class decision do not count, since that accept rules on them.` and the matching clause in the `Unattended accept verb` bullet if any."
prior:
  - id: F1
    status: resolved
    answer: "Every hand-on of the call now withdraws a pending decision the budget rules close (call.go conclude and handOnWith through withdrawClosedDecision), keeping the escalation record so the round awaits a decision again; an attempt whose envelope is already saved is left alone, and a failed withdraw is named in the question with the instruction not to resume. The green route at `false`/`unattended` and the red-gate route both close the accept in RuleBudget, so both are withdrawn."
  - id: F2
    status: resolved
    answer: "arbiterVerb files call.DeferredNote() through boardNoteFiler before printing a resume and errors with FilingFailure's title and body; TestArbiterVerb_FilesTheDeferredNote pins both."
  - id: F3
    status: resolved
    answer: "RuleBudget closes the accept when len(Deferred) < len(OpenBlocking); the stencil leaves the key-to-finding match to the arbiter, as D6's bound needs."
  - id: F4
    status: resolved
    answer: "preRun's autonomy seam and Env.Unattended read through hubgeom.AutonomyWithRefusal and fail closed to unattended. NewReaders' `false` on a failed read closes the budget accept, as unattended does, and the accept verb still refuses for every other cause, so no consumer lifts a bound."
  - id: F5
    status: resolved
    answer: "escalationHeader carries *bool keys written on every record, and ReadEscalationFacts names a record lacking either as unread; an older binary's non-strict yaml.Unmarshal ignores the new keys, which the one-way door covers."
  - id: F6
    status: open
    answer: "Ruled in scope by the parent; unattendedAcceptHold still filters class-decision entries. Carried as F1 with class design."
  - id: F7
    status: resolved
  - id: F8
    status: resolved
    answer: "TestFixReviewOpenFindings drives the real attempt record; the fixer's correction that an absent record reads as ErrNoFixReviewHalt holds."
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
    answer: "The three rows are in TestCirclingVerb_Refusals, and the loop asserts no records and no Finalize acceptances for every row."
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
    answer: "liveRedDetail returns the state of its own read and both call sites pass it through escalateRecording; the other budget sites read the seam once, when the record is written, and their briefs say nothing of the live gate."
  - id: F15
    status: resolved
  - id: F16
    status: resolved
    answer: "deferredBlockingFindings' doc comment now names the checkout limit of the ModTime check."
  - id: F17
    status: resolved
  - id: F18
    status: resolved
  - id: F19
    status: resolved
  - id: F20
    status: resolved
---

### [MEDIUM] The unattended accept still passes open BLOCKING entries of class decision

**Location:** `internal/loomcli/circling.go#unattendedAcceptHold`

**Issue:** At a decision escalation, `unattendedAcceptHold` removes every key in `facts.OpenBlockingDecisions` from the open set before it decides, so under `unattended` an accept passes a round whose ledger still holds BLOCKING entries of class decision open.
D6's bound has no cause or class exception: under `unattended` nothing lands a round with an open BLOCKING finding, and the arbiter at any cause is named.
The parent ruled round 1's F6 in scope, so the record already asks for the change, and the round-1 fixes left the filter, its tests and its help text as they were.
Once the filter goes, `OpenBlockingDecisions` has no production reader left.

## Focus notes

- Closed budget decisions (call.go, budget.go): both hand-on routes withdraw the closed accept or continue before the envelope is saved, so the parent can record its own and `lym loom resume` applies nothing the rules close. That holds on the green route at `false` and `unattended`, on the red-gate route at every level and on a spent continue. A failed withdraw hands on with the failure named. A facts read that errs withdraws nothing, which the F1 self-check commit's trailer explains. I found no route where a closed accept lands.
- RuleBudget: the count check can still open the accept when a deferred finding tracks a ledger entry that is already resolved. Go has no key-to-finding map, and the stencil makes the arbiter match each open entry to a deferred finding, so this is the design the change description states. No bound closes an accept D6 allows: a decision-class BLOCKING entry the fixer is never given can never be deferred, and D6 does not let an undeferred entry be accepted anyway.
- Autonomy consumers: the accept verb and the Bouncer seam fail closed to unattended. The arbiter readers read `false` on a failed read, which closes the budget accept exactly as `unattended` does, and RuleBudget's continue does not depend on the level. Under `false` the prompt does not state the unattended rule, but the accept verb's own fail-closed refusal still binds the arbiter.
- Escalation record marks: a record missing either key reads as unread, which closes both budget options and the unattended accept. An older binary ignores the keys, since its frontmatter read is non-strict YAML. The one-way door and the `loom` blast radius match that.
- Deferred-findings note: the Go driver files it through `ArbiterSeam.FileNote` before the restep and hands back on failure, with the title and body. The `lym loom arbiter` verb files it before printing the resume, errors on failure, and the session driver stencil relays that error to the parent. A re-run rewrites the same slug.
- Brief and record: the two live-red sites now record the state they read. The other budget sites read the seam once, and their briefs make no claim about the live gate. The brief's "which no automatic accept passes" matches the budget rules.
- Docs, spec, stencils, orch role and help text describe the budget route and the unattended refusal as the code behaves, except the class-decision clause the carried finding removes.
- Tests: `FixReviewOpenFindings`, `boardNoteFiler`, the error paths of the unattended refusal, an earlier round's unreadable decision file and the production autonomy wiring are each driven through real code (`fixaccept_test.go`, `boardnote_integration_test.go`, `circling_test.go`, `escalationfacts_test.go`, `readers_integration_test.go`, `wiring_test.go`, `circling_integration_test.go`).
