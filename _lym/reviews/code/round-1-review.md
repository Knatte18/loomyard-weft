---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: docs/research/run-time-savings-study.md:11
    summary: The outcome counts 64 of 67 round-1 continues, while the unchanged rank 3 evidence of the same report counts 66 continue decisions, and nothing tells the reader how the two counts relate.
    fix: "In the preamble outcome at docs/research/run-time-savings-study.md:11, keep the figures 64 and 67 and name what the 67 counts, so it reads against the body's 66 decision continues at line 166. For example, say that the 67 are round-1 continues of every kind: 64 answered a decision-class escalation and 3 were budget continues over open BLOCKING entries, which matches the change description's own split. Make the matching change to the index entry at docs/research/README.md:524. Unverified: the archived run records behind the counts were not read, so the fixer takes the split from the change description, _lym/landing/summary.md, and leaves the rank 3 body as it is."
---

### [LOW] The outcome's 67 continues do not square with the body's 66

**Location:** `docs/research/run-time-savings-study.md:11`, and the same figure at `docs/research/README.md:524`

**Issue:** The new outcome says 64 of the week's 67 round-1 continues answered a decision-class finding.
The rank 3 evidence of the same report, which the diff leaves as it is under `PATTERN-research-preamble`, says that 66 circling decisions read `continue`, from a decision (line 166).
A reader sees 67 continues against 66, and 64 decision-class continues against 66 decision continues, with nothing to reconcile them.
The 64 and 67 come from the decision record and are not in question; what is missing is the line that says what each count counts.
The change description gives the split: 64 decision-cause continues and 3 budget continues.

## Rejected

- The code-scope lens's note on "under rank 3" is no finding. The record asks for the read to be recorded under rank 3, and the diff puts it in the preamble outcome, which names rank 3. `PATTERN-research-preamble` says a change that declines a study leaves the rest of the report as it was, and the constraint wins over the record. The change description says the same.

## Holistic notes

- Scope: `git diff --stat` over the range shows only `docs/research/README.md` and `docs/research/run-time-savings-study.md`, and no code, as the parent's added entry asks.
- Figures: 14 + 8 + 8 + 1 = 31. The index's 16 is 8 introduced plus 8 missed. The record's 17 is those 16 plus the 1 MEDIUM fixed in part.
  The 108/296, 106 runs and the medians the focus names already sit in the rank 3 body, which the rule keeps as it is.
- Citation: `closeVerifiedBlocking` (`internal/shedadapters/bouncerverify.go:113`), called from `blockingEscalationDetail` (`internal/shedadapters/bouncer.go:1613`), closes the BLOCKING keys a verifier confirms fixed before a spent budget escalates.
  The study's claim that the Bouncer already verifies the BLOCKING findings a fixer reports fixed before it escalates holds.
  The study does not name the function. Only the change description does, and the record does not ask for the citation in the study.
- Outcome convention: the status stays `open` because ranks 1, 2, 4 and 5 are not settled. The outcome and the index entry open with `open;`, and the decline gives its reason. This matches the neighbouring entries that settle one part of a study, such as the bug-hunt entry.
- Merge danger: `two-way` and `docs` fit a diff that changes only docs.
- Commit message: no trailer is needed, since the commit has no departure, no loosened check and no bug fix.
