---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/pairteardown/teardown.go:394
    summary: "The added decision asks for a line break in the two doc comments with the wording unchanged, but the comments at internal/pairteardown/teardown.go:394 and internal/pairteardown/claim_test.go:21 are reworded, because no break in the original words passes the comment lint."
    fix: "Leave both comments as they are and defer this finding to the run's parent, for a ruling that accepts the rewording. Restoring the original words is no way out: neither original sentence has a sentence end, a semicolon or a comma before a clause-opening conjunction inside it, which are the only line ends IsSemanticBreak in internal/commentlint/lint.go allows, and left unbroken each line is over the length limit. The parent's choice is to accept the rewording, or to drop the lint requirement for these two lines."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:28
    summary: "The change description does not name TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet in cmd/lym, a test the diff edits and the latest verification did not run."
    fix: "In _lym/landing/summary.md, add a section `## To check by hand` directly before `## Merge danger`, saying that the last full check did not run TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet in cmd/lym, whose cap for internal/landingshed/finalize.go goes back to 1546, and giving the call that runs it: lym gate test --tier 0 ./cmd/lym -- -run '^(TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet)$'. The text may add that the test passes when run alone, as it did in this review."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:31
    summary: "The blast radius says landing, but the diff also restores the fabric remove, anchor, ownership and records code and the push code in internal/gitrepo, which can break without a landing."
    fix: "In the `## Merge danger` section of _lym/landing/summary.md, change the line `**Blast radius:** landing` to `**Blast radius:** fabric`. Leave the door line as it is."
---

The revert is complete.
`77ef2fb2f` has one parent, `50a312b15`, and the tree of `d9548d69e` equals that parent's tree.
HEAD differs from it only in the three comments of `0dcef2050`.
The packages of the diff build and vet clean.

Because the trees are equal, I did not read every piece of the diff line by line:
the restored code is the code that stood on `main` before `77ef2fb2f`.

Verdict on each focus entry:

- **Revert completeness:** no defect.
  Every remaining difference is one of the three reflowed comments, and nothing else is kept or added.
- **The reflow commit:** comment-only.
  The `//gitexec:raw` line stands on one line above its call and keeps its reason:
  `git`'s stderr would leak `fatal:`, which `internal/gitrepo/pull_test.go:80` checks.
  The two doc comments are reworded, which is F1.
- **Commit messages:** the line counts of `d9548d69e` hold, at 6,164 net production lines and 3,644 net test lines.
  The trailer of `0dcef2050` covers the tests, fixture-builder caps and file length caps.
  Its totals are weighed under Rejected.
- **Leftover references:** none.
  The one mention of `internal/landingcore` is the benchmark line the record keeps.

### [LOW] Two doc comments are reworded where the decision asks for a line break only

**Location:** `internal/pairteardown/teardown.go:394`, and `internal/pairteardown/claim_test.go:21`

**Issue:** The added decision asks for "a line break in each of the two doc comments, with the wording unchanged".
`teardown.go` now splits one sentence into two, and `claim_test.go` now reads "asserts this of an entry …: it is kept".
The meaning of both is the same.
`IsSemanticBreak` in `internal/commentlint/lint.go` admits no break inside either original sentence,
so the decision's wording condition and its demand that every gate passes cannot both hold.
The change description names the rewording.
Only the parent can settle the difference.

### [LOW] The change description leaves out a changed test that was not run

**Location:** `_lym/landing/summary.md`, before `## Merge danger`

**Issue:** The diff edits `cmd/lym/filelength_test.go`, and the latest verification did not run its test.
The description does not say so.
I ran the test alone with `--no-carry`, and it passed: `internal/landingshed/finalize.go` has 1546 lines, equal to its cap.

### [LOW] The blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md`, `## Merge danger`

**Issue:** The diff changes production code in `internal/fabricengine`, `internal/fabriccli`, `internal/fabriccore`,
`internal/gitrepo` and `internal/pairteardown` as well as `internal/landingshed`.
A mistake there breaks fabric verbs such as remove and anchor, and pushes, outside any landing.
`77ef2fb2f` called its own blast radius over the same files `fabric`.
The `two-way` door holds: the diff changes no record format, config meaning or stored data.

## Rejected

- Lens code-affected-set, NIT on the `Loosened-Check:` trailer of `0dcef2050`: the totals 59900 and 63546 are quoted from the message of `77ef2fb2f`.
  Counted on the landed trees they are 60172 and 63816.
  The rise is 3,646 against 3,644 lines, so the measured cause stands, and a pushed commit message cannot be amended.
