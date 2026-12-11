---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: The change description calls the door two-way, but the diff adds a field to the tracked plan format that other lym builds read, which the summary spec calls one-way.
    fix: "In `_lym/landing/summary.md`, change the line `**Door:** two-way` to `**Door:** one-way`. Grounds: `loom-final-summary-spec.md` says the door is one-way for a record format another binary reads. A plan written with `**After:**` is a tracked file under `_lym/plan`. An older lym build, or this one after a revert, has `**After:**` outside `cardLabels`, and `parseCardBody`'s default case skips the line and its bullets. So a revert does not undo the effect: such plans silently lose their declared order."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomshed/plancontext.go#undeclaredDependencyFindings
    summary: At the plan gate of a partly run plan, a pending card is refused for naming a done card in its Intent, though a done card can never run after it and the finding's text says it could.
    fix: "In `undeclaredDependencyFindings` (`internal/loomshed/plancontext.go`), report an earlier card only when its number belongs to a card in the `cards` argument. Build a set of `cards`' numbers before the loop, and skip each `earlier` that `planparser.UndeclaredDependencies` returns whose `Number` is not in it. `ValidatePlan` (`gates.go`) passes only the pending cards, so this drops done cards there. `ValidateReworkPlan` and `checkPartPlan` pass `plan.Cards` and keep today's behaviour. In `contracts/specs/loom-plan-checks-spec.md`, change the `dependency-undeclared` entry's opening to: a pending card's `Intent:` names an earlier pending card that its `After:` does not list. Add a row to `TestValidatePlan_CardChecks` (`internal/loomshed/gates_test.go`) where card 1 is done, card 2's Intent names card 1, and no `dependency-undeclared` finding is expected. Unverified: that the table's `done` field marks only card 1 done while card 2 stays pending. Read how `done: true` builds the run state before writing the row."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/planparser/cardorder.go#mentionedCardSpans
    summary: mentionedCardSpans scans the Intent line by line, so a card reference wrapped across lines, such as `cards 1 and` then `3`, names only its first card, and dependency-undeclared misses the rest.
    fix: "In `mentionedCardSpans` (`internal/planparser/cardorder.go`), drop the `strings.Split(text, \"\\n\")` loop and run `cardIDTokens`, `maskCardIDs` and `cardMentionRe.FindAllStringIndex` over the whole text once. `cardMentionRe`'s `\\s+` and `\\s*` match a newline, and `isCardIDByte` treats a newline as a boundary, so ids and the hyphen-glue test behave as they do per line. Add a row to `TestUndeclaredDependencies` with the Intent `Builds on cards 1 and\\n3.` that wants `[]int{1, 3}`."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/specs/loom-plan-spec.md:76
    summary: The spec says insert-card and remove-card rewrite the ids under After as they rewrite every card id, but an entry naming the card remove-card drops is left as written, and the result reports it nowhere.
    fix: "In `contracts/specs/loom-plan-spec.md`, after the line \"`lym loom insert-card` and `remove-card` rewrite the ids under `**After:**` as they rewrite every card id.\", add the line: \"An entry naming the card `remove-card` drops stays as written, and `after-card-unknown` refuses it until the entry is dropped.\" The code needs no change: `movedSlugs` (`renumber.go`) leaves the removed card out of `moves`, so `rewriteCardIDs` leaves its id alone, and `checkAfterEntries` reports it."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: The blast radius `plan` names less than the diff can break, since the new edges also decide batch order and can refuse a resumed run's begun batch.
    fix: "In `_lym/landing/summary.md`, change the line `**Blast radius:** plan` to `**Blast radius:** loom`. Grounds: the diff changes `buildCardGraph`, which `UnmetDependency` uses in `runplan.PendingPartitionKeepingBegun` and `websterengine.rebaselineBatches`. It also changes `CheckBatchOrder`, which `websterengine/partition.go` and `rebaseline.go` call. So a wrong change breaks run dispatch and resume, not only the plan."
---

### [MEDIUM] Merge-danger door is two-way for a plan format change

**Location:** `_lym/landing/summary.md`, `## Merge danger`

**Issue:** The diff adds the `**After:**` field to the plan format, which the Goal itself calls a format change.
Plans live in tracked files under `_lym/plan` and are read by whatever lym build touches the worktree.
A build without this change skips the label and its bullets in `parseCardBody`'s default case, so the declared order is lost without any error.
`loom-final-summary-spec.md` says a record format another binary reads makes the door one-way.

### [LOW] A pending card naming a done card is refused at the plan gate

**Location:** `internal/loomshed/plancontext.go#undeclaredDependencyFindings`

**Issue:** `ValidatePlan` (`gates.go`) passes only the pending cards to `planContextFindings`.
`UndeclaredDependencies` still checks each pending card against every earlier card in `plan.Cards`, done ones included.
The batchers only ever get the remaining cards (`runplan/pending.go`), so a done card cannot run after a pending one.
The finding's text says a batch could run the pending card ahead of the done card, which is false.

### [LOW] Wrapped card references are missed

**Location:** `internal/planparser/cardorder.go#mentionedCardSpans`

**Issue:** The loop splits the Intent on newlines before matching `cardMentionRe`.
So `cards 1 and` followed by `3` on the next line names only card 1, and a `card` whose number sits on the next line names nothing.
The focus asked about exactly this case.

### [LOW] The renumber claim leaves out the removed card's entry

**Location:** `contracts/specs/loom-plan-spec.md:76`

**Issue:** `rewriteCardIDs` rewrites the ids of moved cards, so entries naming a moved card follow a renumber.
An entry naming the card `remove-card` drops is left as written, and neither `RewrittenRefs` nor `ProseMentions` reports it.
`after-card-unknown` is what catches it later, which the plan spec does not say.
No renumber test drives an `**After:**` bullet.
This guards nothing critical, because the entry check catches a stale id, so the missing test is not a finding of its own.

### [LOW] Blast radius narrower than what the diff can break

**Location:** `_lym/landing/summary.md`, `## Merge danger`

**Issue:** The new declared edge feeds `UnmetDependency` and `CheckBatchOrder`.
They decide dispatch order and can refuse a resumed run's begun batch.
That reaches run execution, which `plan` does not name.

## Rejected

- code-correctness F3, the joined plan raising `dependency-undeclared` for a part card's bare `card N`: once the join renumbers the cards, that reference in the joined Intent really is stale. The finding's way forward, rewording the Intent, is the right repair, so the check is surfacing a genuine defect in the joined plan.
- code-affected-set F1, the weaver batch prompt not listing `After` cards: the Goal asks for a declared field, a plan check and batch ordering. Listing related cards in the weaver prompt is a separate feature, and nothing the diff changes makes that prompt wrong.
