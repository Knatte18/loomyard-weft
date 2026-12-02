---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: pattern/PATTERN-test-speed.md:290
    summary: Critical is defined to include a break that lets a refused step through, which every refusal and guard meets, so every refusal again needs a test of its own and a missing one is again a finding, the per-refusal rule the entry removes
    fix: "Drop the clause \"or lets a refused step through\" from the definition of critical everywhere it appears, leaving \"a break that lands wrong code, loses data, or corrupts a record or run state\": `pattern/PATTERN-test-speed.md:290`, `contracts/stencils/loom/loom-rubric-code-review.md:142`, `contracts/stencils/loom/loom-rubric-plan-review.md:99`, `contracts/stencils/loom/loom-rubric-discussion-review.md:29` and `contracts/stencils/burler/burler-fix-check-rubric.md:24`. `contracts/specs/refusal-spec.md:45` already uses that list (\"a correctness halt whose miss would land wrong code, lose data or corrupt a record or run state\") and stays, so all six files then carry one definition."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/loom/loom-rubric-code-review.md:153
    summary: The patterns and the refusal spec say a missing test for a single case or an unreached refusal is never a blocking finding, but the rubrics' critical-case missing-test finding carries no severity cap, so a reviewer may block on it
    fix: "Cap the critical-case missing-test finding below BLOCKING in each rubric that raises it, matching `pattern/PATTERN-test-speed.md:292` and `contracts/specs/refusal-spec.md:48`. In `loom-rubric-code-review.md` end the bullet at line 153-154 with \"; such a finding is MEDIUM at most, never BLOCKING\". In `loom-rubric-plan-review.md` lines 97-99 and 167-168, and in `loom-rubric-discussion-review.md` lines 26-29, add after the \"unless … critical\" clause that the finding it then raises is never BLOCKING."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/loom/loom-rubric-plan-review.md:169
    summary: "The new sentence \"A card that names no test reaching the refusal is no finding\" now precedes the unchanged \"So is one whose named input an upstream check rejects\", so that rule, which the entry did not ask to change, reads as no finding"
    fix: "In the Reachability bullet, move the unchanged sentence up to directly follow line 166 and give it its own subject: \"A card whose named input an upstream check rejects is a finding too; the finding names that upstream check.\" Then keep the no-test sentence (lines 167-168) after it."
  - id: F4
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: contracts/stencils/harden/harden-rubric-review.md:111
    summary: The hardener rubric gets the never-a-finding half of the entry's rubric rewrite but not the half that lets a review ask to merge or drop narrow tests, which the entry asks of all five named rubrics
    fix: "Append to the \"No finding for a missing test alone\" bullet (lines 111-114) one sentence: \"A finding may ask to merge narrow tests into one broad test, or to drop a narrow test a broad one already catches.\""
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: pattern/PATTERN-test-speed.md:312
    summary: "The unchanged \"A redundant test is a finding exactly as a missing one is\" still says a missing test is a finding in general, against lines 292-293, under which it usually is no finding"
    fix: "Reword line 312 to \"A redundant test is a finding, as a missing test for a case that broke before or guards something critical is.\""
  - id: F6
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: contracts/stencils/loom/loom-block-plan-cards.md:51
    summary: "After the edit, \"A propagated raw I/O error … is exempt\" follows a sentence about which refusals name a test, so it no longer says what the error is exempt from"
    fix: "Reword line 51 to \"A propagated raw I/O error, which `refusal-spec.md` exempts as transient, needs no named input and no test.\""
---

### [BLOCKING] Critical covers every refusal, so the per-refusal test returns

**Location:** `pattern/PATTERN-test-speed.md:290`, and the same clause in `loom-rubric-code-review.md:142`, `loom-rubric-plan-review.md:99`, `loom-rubric-discussion-review.md:29` and `burler-fix-check-rubric.md:24`.

**Issue:** A case gets its own test, and its missing test is a finding, when it guards something critical, and critical includes "a break that … lets a refused step through".
A broken refusal or guard always lets its refused step through, so every refusal is critical under this wording.
Run the board's own example, `risk-tier-by-paths` round 2 F18 (two refusals without a message test), through the new Code-Review rubric: each refusal is critical, so each missing test is still a finding.
The entry asks that "no rule asks for a test per refusal, branch or key"; this clause reinstates that rule.
`refusal-spec.md:45` leaves the clause out, so the spec and the rubrics also disagree on which refusals are critical; one definition closes both.

### [MEDIUM] The rubrics may block where the patterns say never

**Location:** `contracts/stencils/loom/loom-rubric-code-review.md:153`, with `loom-rubric-plan-review.md:97-99`, `:167-168` and `loom-rubric-discussion-review.md:26-29`.

**Issue:** `PATTERN-test-speed.md:292` says a missing test for a single case "is never a blocking review finding", and `refusal-spec.md:48` and `PATTERN-refusal-way-forward.md:12` say the same of an unreached refusal.
The rubrics state "never BLOCKING" only for the non-critical cases and give the critical-case finding no cap, so a reviewer following the rubric can block on what the pattern says never blocks.

### [MEDIUM] Plan-Review's upstream-rejected input rule reads as no finding

**Location:** `contracts/stencils/loom/loom-rubric-plan-review.md:169`

**Issue:** "So is one whose named input an upstream check rejects" used to follow "… is a finding"; it now follows "A card that names no test reaching the refusal is no finding …".
Only the trailing "the finding names that upstream check" hints at the intended verdict, and the entry did not ask to change this rule.

### [LOW] Hardener rubric lacks the merge-or-drop permission

**Location:** `contracts/stencils/harden/harden-rubric-review.md:111`

**Issue:** The entry asks each of the five named rubrics to let a review ask to merge or drop narrow tests.
The other four carry it; the hardener rubric only says a missing test is no finding by itself.

### [LOW] "Exactly as a missing one is" contradicts the new rule

**Location:** `pattern/PATTERN-test-speed.md:312`

**Issue:** Two bullets above, a missing test is no finding unless the case broke before or guards something critical; the unchanged bullet still equates redundant and missing tests as findings.

### [NIT] What a raw I/O error is exempt from

**Location:** `contracts/stencils/loom/loom-block-plan-cards.md:51`

**Issue:** The sentence before now concerns when a card names a test, so "is exempt" no longer names what it exempts.

## Focus verdicts

- Rubric coverage: all five named rubrics make an ordinary single-case missing test no finding and never BLOCKING; F1 and F2 undo this for refusals, and F4 is the hardener rubric's missing merge-or-drop half.
- Pattern coverage: `PATTERN-refusal-way-forward`, `PATTERN-test-speed` and both `PATTERN.md` index lines carry the broad-test rule, and each index line matches the declared text in this round's constraints. `PATTERN-fabric-core.md` is untouched.
- Leftover per-case asks: none in `contracts/stencils/darn`, `contracts/stencils/drift` or `contracts/orchrole` is in scope. `darn-template-write.md:119` asks for a test reaching a bug, which is a case that broke before. `burler-step-fix.md:58` agrees with the narrowed coverage-gap definition. The review lenses in `internal/lenses/template.yaml` still ask for a row per branch; the change description states the deferral, since a Go test pins them, and board note `lenses-broad-tests` exists.
- Internal consistency: the four files agree that a refusal always needs a named input and a named test only when it broke before or guards something critical. They also agree on the raw I/O and wiring-guard exemptions. They disagree on the definition of critical (F1) and on blocking (F2).
- Scope: only `.md` files change. The `refusal-spec.md` and `loom-block-plan-cards.md` edits are forced by the pattern and the Plan-Review rubric they serve.
- Stencil wording: the Test economy redundancy findings and the record-every-finding rule stay intact; F3 is the one weakened rule.
- Tooling names: the changed files are the repository's own patterns, specs and stencils, whose subject is the tooling itself, so their names are no finding. The definition of critical differs between files (F1).
- Merge danger: `two-way` with blast radius `reviews` fits a text-only change to stencils and patterns that changes no record format, config meaning or data.

## Rejected

- code-correctness F4, critical defined differently in `refusal-spec.md`: merged into F1, whose fix leaves one definition.
