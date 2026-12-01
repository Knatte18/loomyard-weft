---
verdict: BLOCKING
prior:
  - id: F1
    status: resolved
    answer: "The parent's call is recorded in the added entry 'Added after Discussion (arbiter, 2026-12-01): D1 keeps its line targets and names the cuts that reach them', which picks choice (b) and keeps both line targets. The work that call orders is raised as F2."
findings:
  - id: F2
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:241
    summary: "The arbiter's entry orders per-file engine cuts in D1's rationale and the Notes, but no per-file cut is named anywhere, and the body still carries the Open risk sentences the entry replaces; the record's own estimates leave the engine at 18,084 to 20,084 lines, not 17,500."
    fix: "Edit _lym/discussion/decision-record.md in three places so the record carries what the entry at :241 orders. (1) D1's rationale (:53) and the Notes bullet of explorer estimates (:309): replace the category estimates with a per-file table of internal/fabricengine, one row per file that changes, giving its lines at 0e4f21e36, its lines after the cut, and the decision that causes the cut (D2 reader, D3 runner, D4 parser moved to internal/gitrepo, D5 rule moved to the core, D6 comment cut, dead helper). Count each line once: a post-cut count is everything left in the file, comments and blanks included, so a comment inside a removed runner is not also in the comment row. The bar: the post-cut counts of all files, changed and unchanged, sum to at most 17,500, from 34,584 at 0e4f21e36, a cut of 17,084. Measured at 0e4f21e36 with a line counter over the non-test .go files of internal/fabricengine: 34,584 lines, of which 7,714 are comment lines (trimmed text opens with //), 2,603 blank and 24,267 code. doc.go is 757 lines, 756 of them comment. The 26 files that hold a map[fabriccore.ActionKind] runner map total 13,355 lines, among them pushclassified.go 1,187, remove.go 1,062, add.go 963, pull.go 898, replay.go 849 and remoteteardown.go 712. destroy.go is 2,807 lines with 749 comment lines and stays the one file of destructive runners. The estimates for runners, reads, dead helpers and D5 (10k to 12k) count the code, comments and blanks of the removed code, and the comment estimate (4.5k of 7,714) counts comments of the same files, so show them net of one another: with the 3.2k comment lines that remain, 17,500 needs the 26,870 code and blank lines cut to about 14,300, a cut of about 12,600. (2) Where the named cuts reach 17,500 only by giving up what the record keeps, as the entry says, name the give-up in D1's rationale and amend the keeping decision: for example D6's contract-and-reason comments, the scope of doc.go, or a D2 read or D3 runner kept. Verified: the record's estimates top out at a 16,500-line cut, which leaves the engine at 18,084, 584 lines above the bar, and fabric at 18,084 + 20,101 + 600 + 1,000 = 39,785 at best and 40,285 with 1.5k of client growth, above 40,000; so both targets are reached only by the further cuts or give-ups the table names. Unverified: whether the per-file cuts reach the bar, because each file's size after the design is known only once the design is built; the table must show the sum, not assert it. (3) Open risks (:271-275): replace the sentences that the estimates fall short by 0.6k to 2.6k with no source named and that the plan names the cuts with a statement that the named per-file cuts reach D1's targets, the remaining risk being only that the per-file sizes are estimates; keep the sentence that a landing short of a D1 target fails its criterion. Set the Notes bullet at :315 to the per-file sum."
---

### [BLOCKING] The cuts the arbiter's entry promises are named nowhere in the record

**Location:** `_lym/discussion/decision-record.md:241`, with the sites the fix changes at `:53`, `:271-275`, `:309` and `:315`.

**Issue:** The focus asks whether D1's two line targets agree with the Notes' sizing and whether the Open risks leave a gap's source to the plan.
Measured at `0e4f21e36`, the engine is 34,584 lines, fabric's other three packages 20,101 (core 12,874, layout 2,297, cli 4,930), so D1's 54,685 before figure holds.
The Notes' estimates cut 14.5k to 16.5k lines.
That leaves the engine at 18,084 to 20,084 lines against the 17,500 target, and fabric at 39,785 to 42,285 against below 40,000.
Only the Notes' last bullet reaches 39,701, and it does so by assuming the engine target is met.
Even the best-case engine fails the fabric target when the client packages grow by the upper estimate: 18,084 + 20,101 + 600 + 1,500 = 40,285.
So neither target is reachable by the arithmetic the record states.

The arbiter's entry keeps both targets and orders the gap closed by naming per-file cuts in D1's rationale and the Notes.
That settles the decision part of round 2's F1.
The amended record does not yet carry the result.
D1's rationale at `:53` still says the target follows from the engine's composition, the Notes at `:309` still list category estimates with no file named, and the Open risk at `:271-275` still has the unnamed 0.6k to 2.6k gap that the entry says is replaced.
The gap's source therefore stays with the plan, which the rubric's deferred-research bullet makes a finding.

The estimates may also double-count.
Of the engine's 34,584 lines, 24,267 are code, 7,714 comment and 2,603 blank.
The runner and read estimates (10k to 12k) are cuts of whole files' lines, comments and blanks included, while the 4.5k comment cut draws on the same files.
Keeping 3.2k comment lines, 17,500 needs about 12,600 of the 26,870 code and blank lines gone, which the estimates reach only if their overlap with the comment cut is nil.
