---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: handler
    location: pattern/PATTERN-one-job-text.md:25
    summary: The background says the repeated-line list only shrinks, but a change that raises an entry of repeatedLineList or adds a set to it passes the scan, and the background names no bound for that, unlike PATTERN-file-length's ratchet.
    fix: "In pattern/PATTERN-one-job-text.md, extend the `Bound:` bullet (line 33) with a sentence in the style of pattern/PATTERN-file-length.md's second bound: the scan cannot tell a raised or added entry of `repeatedLineList` from one listed when the scan began, so such a change passes and review holds the list closed. Leave the test code as it is: no test of this package can see the list's earlier state."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-heddle-instructions.md:72
    summary: The background's carrier list under Placing an instruction still names only a spec printed by its own verb for shared rules, while internal/heddleengine/placement-rules.md and pattern/PATTERN-one-job-text.md now name a fragment the stencils include as a carrier too.
    fix: In pattern/PATTERN-heddle-instructions.md line 72, add the item "a fragment the stencils include" to the carrier list, right before the item naming a spec under contracts/specs printed by its own verb.
  - id: F3
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: pattern/PATTERN-one-job-text.md:8
    summary: The study's proposed entry ends with the clause that every other text includes or names the owning text; neither the landed PATTERN.md line nor its background states that clause as a rule.
    fix: "In pattern/PATTERN-one-job-text.md, add to the first rule bullet (line 8) the sentence: Every other text that needs the job's rules includes the fragment or names the verb or spec, and restates none of them. Leave PATTERN.md's overview line unchanged, which keeps it under its headroom line."
  - id: F4
    severity: LOW
    class: design
    origin: handler
    location: contracts/stencils/jobtexts_test.go:60
    summary: The phrases field's comment says phrases are matched case-insensitively, but jobPhraseSentences lower-cases only the sentence, so a later row's phrase with a capital letter would never match and its scan would pass silently.
    fix: "In contracts/stencils/jobtexts_test.go, change the comment above the `phrases` field (line 59) to say each phrase is written in lower case and matched against the lower-cased sentence. That states the contract a new row must keep and leaves containsAny, which other scans share, unchanged."
  - id: F5
    severity: NIT
    class: consistency
    origin: handler
    location: contracts/stencils/jobtexts_test.go:63
    summary: "The doc comment of jobPhraseRows reads \"a row's phrase in a text its owns rejects fails the scan\", which is garbled."
    fix: "In contracts/stencils/jobtexts_test.go line 63, reword the comment to: jobPhraseRows is the phrase table: a row's phrase in a text its owns function rejects fails the scan."
---

### [MEDIUM] The shrink-only list has no stated bound for growth

**Location:** `pattern/PATTERN-one-job-text.md:25`

**Issue:** The board entry's operator decision says the list of today's repeats may only shrink, and the background says it "only shrinks".
`repeatedLineFailures` fails a set that shares more lines than its entry, an unlisted set, an entry set too high and a stale entry.
A diff that adds a new copy and raises the entry, or adds the new set to `repeatedLineList`, passes.
No test of this package can see the list's earlier state, which `PATTERN-file-length`'s background also admits for its ratchet: it states the bound and leaves review to hold the list closed.
This background states no such bound, so a reader takes the list as mechanically closed when it is not.

### [LOW] The heddle background's carrier list lacks the fragment

**Location:** `pattern/PATTERN-heddle-instructions.md:72`

**Issue:** The diff makes a fragment a carrier of shared rules in `internal/heddleengine/placement-rules.md` and in the new background.
The carrier list in `PATTERN-heddle-instructions`'s "Placing an instruction" section still offers only the spec, so the two rule documents disagree on where a shared job's rules go.

### [LOW] The background lacks the study entry's "every other text includes or names it" rule

**Location:** `pattern/PATTERN-one-job-text.md:8`

**Issue:** The study's proposed entry closes with "every other text includes or names it".
The landed overview line drops it to stay under the headroom line, which is fine, but the background's rule bullets never say it either.
They cover a rubric, a reader's own note and how a pointer names its target.
Only `placement-rules.md` states that every other text includes or points at the owner.

### [LOW] The phrase table claims case-insensitive matching that holds only for lower-case phrases

**Location:** `contracts/stencils/jobtexts_test.go:60`

**Issue:** `jobPhraseSentences` passes `strings.ToLower(sentence)` to `containsAny` with each phrase as written.
`editRulePhrases` is all lower case, so today's row works.
Each later task adds a row, though, and a phrase such as a PATTERN ID or a capitalised verb name would never match, and the guard would stay quiet.

### [NIT] The jobPhraseRows doc comment is garbled

**Location:** `contracts/stencils/jobtexts_test.go:63`

**Issue:** The phrase "in a text its owns rejects" does not parse.

## Rejected

- code-correctness, LOW: the `//lym:watch` lines of both new guards lack `internal/testkit/scankit/*.go`. Rejected. The same package's scankit-walking guards in `engineterms_test.go` and `citation_enforcement_test.go` watch no scankit either, and a whole gate always runs the guards. Following the package's own convention is no defect of this diff.

## Holistic notes

- The diff fixes rows 1, 2, 3, 7 and 11 in the texts each row names, and each text now matches its siblings word for word: the hub-wide config paragraph, the external-tools sentences and the sandbox-hub exception.
  Of the operator decisions, only the shrinking list falls to this task.
  The tmux-tier, Weaver, lym-bug and title-cap decisions belong to rows and jobs the study assigns to later tasks.
  Their absence is no scope gap, and the diff leaves `lym loom validate-description` alone, as it should.
- The phrase table's first and only row is the edit rule.
  The removed `TestStencils_NoEditRuleRestatement` checks move to it, and its synthetic cases return as `JobPhraseSentences_*` rows with exact equality, which is stricter than the old substring checks; no check was loosened.
- `lym gate test ./contracts/stencils` passed on this tree: 148 tests, none failed.
  The 63 list entries match the summary's count.
- The change description's claims hold against the diff; the merge-danger call, two-way with blast radius `stencils`, fits a change to agent texts and tests.
