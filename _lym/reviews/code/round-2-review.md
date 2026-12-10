---
verdict: APPROVED
findings:
  - id: F1
    carries: F1
    severity: MEDIUM
    class: decision
    location: internal/heddleengine/orchprompt.go#orchPromptText
    summary: "ORCH.md shows only the orch-prompt entries of the orch's system prompt; entries aimed at claude-prompt or agents-prompt also reach an orch session and are only pointed to through HEDDLE.md. No added entry settles this; the record's Rulings entry arbiter-r1-92f595 chose option (a)."
    fix: "Two choices for the run's parent. (a) Accept the gap, as ruling arbiter-r1-92f595 already did: leave orchPromptText and its intro as they are. (b) Build it: in orchPromptText, also list every entry that reaches an orch session of the hub's orch engine, in Layers.Ordered order, and drop the intro line that sends the reader to HEDDLE.md for them. Unverified: how RenderOrchPrompt would learn the hub's orch engine, since it takes only boltDir."
prior:
  - id: F1
    status: open
    answer: "No added entry settles it, so it stays open and is carried. The record's ## Rulings entry arbiter-r1-92f595 already chose option (a), keep ORCH.md as built, and the diff did not change orchPromptText since."
  - id: F2
    status: resolved
    answer: "TestReplayer's NameAndClaims now fails on !r.Claims(OrchPromptFileName) and on r.Claims(\"sub/\"+OrchPromptFileName); the subtest stays parallel and no test in the package calls InstallOrchRoleReader."
  - id: F3
    status: resolved
    answer: The HasPrefix title check is gone and the role item opens at the widened fence, so neither the title nor the role section's heading sentence is pinned.
  - id: F4
    status: resolved
    answer: "saveLocked's doc comment now reads that the lock also covers the overview and the orch prompt file it renders."
---

## Scope of this round

Incremental round over the fixes for round 1's findings, in the files `round-2-changes.md` lists:
`internal/heddlecli/verbs.go`, `internal/heddleengine/orchprompt_test.go` and `internal/heddleengine/replayer_test.go`.
No new BLOCKING defect sits on a changed hunk, so the review raises no new finding.

### [MEDIUM] ORCH.md shows only the orch-prompt part of the orch's system prompt

**Location:** `internal/heddleengine/orchprompt.go#orchPromptText`
**Issue:** Carried from round 1's F1, which the parent holds.
Entries aimed at `claude-prompt` or `agents-prompt` also reach an orch session, and ORCH.md only points to them through `HEDDLE.md`.
The record's ruling `arbiter-r1-92f595` chose to keep ORCH.md as built, but no added entry settles the finding, so it stays open for the parent.

## Focus entries

- **TestReplayer's NameAndClaims (`internal/heddleengine/replayer_test.go:79`).**
  Verdict: not a defect.
  The condition now holds `!r.Claims(OrchPromptFileName)`, so dropping `OrchPromptFileName` from `Replayer.Claims` (`internal/heddleengine/replayer.go`) makes it true and the subtest fails.
  It also holds `r.Claims("sub/"+OrchPromptFileName)` on the must-not-claim side, and `Claims` compares the path by equality, so a nested path is unclaimed.
  The subtest keeps `t.Parallel()`; a grep of the repository finds `InstallOrchRoleReader` called only in `cmd/lym/main.go`, never in a test.
- **TestRenderOrchPrompt (`internal/heddleengine/orchprompt_test.go`).**
  Verdict: the fix landed as asked.
  The `# Orch prompt` title check is gone, and the role item opens at ```` ````markdown ````, holding neither the `## Orch role` heading nor its sentence.
  The data items stay: the glossary entry under `lym` and the repository entry under `**repo**` in order, the role in a fence widened past its backtick run and placed after them, and the side-file table with the escaped pipe.
  The ordered list still pins the `## System prompt` and `## Side files` headings and the table's header row as order anchors.
  Those are static prose a person reads, but they were already pinned at round 1 and are not a BLOCKING defect, so this incremental round does not raise them.

## Rejected

- `InstallOrchRoleReader`'s returned restore function has no caller: `cmd/lym/main.go` drops it and no test calls it.
  It sits in `internal/heddleengine/orchprompt.go`, a file this round's changes do not list, and is not BLOCKING, so it is not raised here.
- Round 1's F3 commit carries a `Loosened-Check:` trailer with no measured cause.
  `TestRenderOrchPrompt` is new in the review range and does not exist at the review base, so the loosened-check rule does not apply.
