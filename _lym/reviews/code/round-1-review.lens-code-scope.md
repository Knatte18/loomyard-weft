```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to the board entry's goal points.

**Decisions.** These are the goal points under `## Goal` of `_lym/discussion/decision-record.md:12-22`. The record has no `Added after Discussion` entries.
- G1: a part with no `depends_on` edge to a run in flight, a released task or another split's draft that changes one of its packages
- G2: an edge to a task already landed
- G3: a cost line whose line count is not the sum of its package lines
- G4: a criterion or risk not carried as the record's whole bullet
- G5: a slug the board would refuse, checked before filing
- G6: a darn part past the size cut
- G7: a board merge of filed parts that leaves a decision id in no part's record, where the merge runs through lym
- G8: the second review seat is no part of this task

**Per change:**
- C1, the `SectionBullets` and `renderBullets` change to read and write an indented paragraph after a blank line (`internal/discussionparser/partsplice.go`, `partsplice_test.go`): G4. The study says the record parser cut the bullet short (`raddle-stencil-tune.md:219`).
- C2, `criterion-cut` and `risk-cut` in `check.go` `coverage`, with their `check_test.go` row: G4.
- C3, `depends-landed` and `landed` in `check.go`, with their row: G2.
- C4, `depends-missing`, `missingDependencies`, `isPart`, `sharedPackage` and `BoardEntry.Paths` in `check.go`, with `storedPartPackages`, `readStoredProposal` and the `Paths` fill in `loomcli/raddlecontext.go`, their tests and the `peer-run` fixture: G1.
- C5, `slugNamed` and the `cost_line` names-the-task escape in `missingDependencies`, `check.go:174-175`: no decision (finding 1).
- C6, `cost-line-sum` in `check.go` `partSizes`, with `changedLinesPattern`: G3.
- C7, `darn-over-size` and `darnSizeCut` in `check.go` `partSizes`: G6.
- C8, `Filing` skipping `depends-landed` and `depends-missing`: G1 and G2. The entry places the checks after Raddle-Write and before Raddle-File (`decision-record.md:7`) and has them refuse back to the writer. Traced.
- C9, `checkMergeKeepsDecisionIDs` and `recordDecisionIDs` in `raddlestore.go`, the call in `board.go` `MergeTasks`, the `boardengine/doc.go` paragraph and `TestMergeKeepsFiledDecisionIDs`: G7.
- C10, the `cost_line` fixture edits in `fixture_test.go`, `loomshed/raddlecheck_test.go`, `loomcli/raddleverbs_test.go` and `SlugFiledTwice`: forced by C6.
- C11, the spec entries in `raddle-proposal-spec.md` (new checks, the Raddle-File skip, the `&lt;N&gt; changed lines` form, the example `cost_line`): forced by C2, C3, C4, C6, C7 and C8.
- C12, the stencil hunks in `raddle-template-agent.md`:
  - the hard 2,000-line cut and the arras fallback: forced by C7
  - "give no part an edge to a task that is done": forced by C3
  - the `&lt;N&gt; changed lines` form: forced by C6
  - the whole bullet with its later paragraph: forced by C1 and C2
  - the overlap named in `cost_line`: traces to C5, which has no decision
- C13, the outcome line in `docs/research/README.md` and in the preamble of `raddle-stencil-tune.md`: forced by C2–C9 under `PATTERN-research-preamble`.

**Per decision:**
- G1: C4, C8 (escape C5 untraced)
- G2: C3, C8
- G3: C6
- G4: C1, C2
- G5: no change in the diff. `slug-invalid` (`check.go` `slugs`, `ValidateSlug` = `ValidateEntrySlug` + `ValidatePairSlug`) landed on 2026-11-21 in `cefa47e4e`, after `single-repo-records-branches` (11-19). The base already holds it (base `check.go:45,550-552`), and `slug-taken` covers a collision. It runs at propose and approve, before filing. The ask is met at base, so there is no finding.
- G6: C7
- G7: C9
- G8: nothing builds the second review seat. Correct.

## Findings

1. **MEDIUM, scope.** `internal/raddleparser/check.go:174-175` (`missingDependencies`, `slugNamed`). G1 asks to refuse any part with no `depends_on` edge to an open task that changes one of its packages (`decision-record.md:14`), and states no exemption. The diff adds one: a part passes when its `cost_line` names the task's slug. The entry did not license that, and any `cost_line` that mentions the slug for whatever reason silences the check. The summary owns the call as its own design decision (`_lym/landing/summary.md:32-34`); no parent entry records it. The same change rewrote the stencil rule "and tell the operator which and why" into naming the slug in `cost_line` (`raddle-template-agent.md` diff, lines 20-25), which drops the tell-the-operator rule.
   - Fix: drop the escape so the check refuses as the entry states, or defer to the parent to record the exemption.

Tool calls:
1. `git show` of base `check.go` plus a grep of `raddle-stencil-tune.md`: to learn whether `slug-invalid` predates the diff and what the study's slug fault was. The manifest held only the current file.
2. `git log -S CheckSlugInvalid`: to date the `slug-invalid` check against the study's split. My context had no history.

No throwaway repositories created.
