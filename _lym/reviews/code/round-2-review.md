---
verdict: APPROVED
findings:
  - id: F1
    carries: F1
    severity: LOW
    class: decision
    location: internal/batcher/dag.go:217
    summary: "The new edge orders only cards that name an unparsed glyph ref, so a dependency that no ref expresses, which may be what issue #440's card 7 had on cards 2 to 6, stays invisible to the batcher."
    fix: "Defer to the run's parent, who chooses one of two options. (a) Accept the gap. The edge covers dependencies an unparsed code-symbol ref signals, and `_lym/landing/summary.md` states under its design decisions that a dependency no ref shows stays invisible. (b) Build the goal's second branch, a plan check that rejects a card whose dependencies are not declared. That needs a declared-dependency field the plan format lacks, so it belongs to a new task. The decision record's `## Rulings` holds ruling arbiter-r1-963d71, which takes (a) and files board note dag-batcher-run-followup-963d71. The prior-findings rules let this round resolve a held finding only by quoting a listed added entry, and none is listed, so the parent closes it on that ruling. Unverified: card 7's refs in `temperature-radial-columns`, since neither its plan nor its halt note was found."
prior:
  - id: F1
    status: open
    answer: "No added entry is listed for this round. Ruling arbiter-r1-963d71 in the record's `## Rulings` accepts the gap, and the parent closes it on that ruling."
  - id: F2
    status: resolved
    answer: "The subtest now creates `src` under the temp root. The old RefFile read the symbol as a path, since its last segment holds a dot, so the open walks into `src` and meets a component of 452 bytes, past Linux's 255-byte NAME_MAX. That fails with ENAMETOOLONG, which diskSizes.Lines returns as an error and does not read as an absent file."
  - id: F3
    status: resolved
    answer: "refUnit now returns no unit for an unparsed glyph, so RefFile, RefScope, targetDir and seedByPath all read such a ref as naming no file and no directory. RefCovers alone reads it by its spelling, through comparedScope, which keeps a later Delete or Rename of that ref from joining its writer's batch. The fixer's reason for that difference holds."
  - id: F4
    status: resolved
---

### [LOW] Dependencies no ref expresses stay invisible to the dag batcher

**Location:** `internal/batcher/dag.go:217`

**Issue:** This carries round 1's F1.
The `unparsed[i] || unparsed[j]` edge keeps plan order around any card that names a glyph-shaped ref the plan's language cannot parse.
The summary and commit 82bdc1ed1 describe it that way:
the summary's design decisions say outright that a dependency the cards' refs do not show stays invisible.
The commit's `Root-Cause:` names the parse blindness, not a full fix of #440.
On the focus question, the description is therefore accurate about what the edge covers and what it leaves out.
Whether card 7 of the original plan named an unparsed ref is still unestablished.
The rubric says a finding a ruling settles is not raised again,
but the prior-findings rules let this round resolve a held finding only by quoting a listed added entry, and none is listed.
Those rules win, so the finding stays open at LOW for the parent to close on ruling arbiter-r1-963d71.

## Focus notes

- estimate_test.go: the new subtest fails on the pre-fix code. `hasFileExtension` sees the dot in `Core#Casing.Configure(...)`, so the old RefFile returned the symbol as a file.
  The created `src` directory lets the open reach the 452-byte component, which fails with ENAMETOOLONG rather than ENOENT.
  The expected peak, startup + 8 + 7 + 7, matches loadCard: target and use messages, plus package and tests context for `internal/s`, with no file read.
- targetdirs.go: RefFile, RefScope, targetDir and seedByPath all agree through refUnit's `UnparsedGlyph` check, and none of them reads such a ref as a file or directory.
  comparedScope is the one deliberate exception, documented on RefCovers.
- run.go clipBytes: both loops are now bounded.
  head stays in [0, 300] and tail in [len-600+head, len], so every index is in range, even on a run of continuation bytes at either end.
  `text[tail:]` with tail equal to len(text) is an empty string, so it cannot panic.
- dag.go edge: covered under F1 above.
