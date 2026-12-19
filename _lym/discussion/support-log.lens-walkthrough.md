```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism end to end on one concrete case and checked the end state against the decision's purpose.

**Findings**

- **MEDIUM — D6 and the D6 Review criterion: four of the six packages can never get the `tier1` before/after figures D6 asks for.**
  - Case: `internal/planparser`. It has no `tier1` test.
  - `PATTERN-test-speed` says `lym gate test` fills `{test_targets}` only with packages that hold a test of the tier. So the run's "whole-package `tier1` gate call over the six packages" starts no `planparser` binary, and `lym gate report --slug test-cut-loom-plan` gets no `tier1` cost row for it.
  - The same holds for `loomrecipe` and `loomengine`. It also holds for `planglyph` after D4, since it then still has `tier1` tests but `planparser` never had any.
  - The Constraints table's zeros for those packages come from rows of unknown source. The run's own call cannot reproduce them.
  - Fix: state that a package with no `tier1` test has no `tier1` figure and reports "no `tier1` test" before and after. Or name the tier whose call does measure it.

- **MEDIUM — D2 against D5 (`burlerengine`): one test lands in both "keep as a row" and "delete".**
  - Case: an engine test that asserts the review result for each shuttle outcome, such as the `Outcomes` tests.
  - D2 makes "the mapping from a shuttle outcome and the gate's answer to a review or fix result" a pure function with table rows. D5 deletes "the shuttle's outcome mapping in `burlerengine`" as a re-check of a lower package.
  - Applied to that test, D2 keeps its cases as rows and D5 deletes them. The record never says where burler's own mapping ends and the shuttle's begins.
  - Fix: D5 should name what it deletes as assertions on the shuttle's own classification of a session, such as finished or dead, which the shuttle tests own. Burler's mapping from that class to a review or fix result stays as D2's rows.

- **LOW — D4 (`loomcli`): `lintfamily` has nowhere to go.**
  - Case: the `lintfamily` flow. It runs lint verbs over plain repositories, not a hub template.
  - D4 folds each single-case flow "into the family whose hub shape it shares, or goes where D2 moved its rule". No family shares a plain-repo shape, and D2's candidate list does not include the lint rule.
  - So the mechanism has no end state for this flow. Fix: drop `lintfamily` from the list, or say it stays as its own flow.

- **LOW — D4 and D5 (`loomrecipe`): the line between `shedengine`'s routing and loom's routing is unclear.**
  - Case: `TestBounceRouting_BudgetExhaustionBlocks`. D5 deletes `shedengine`'s routing in the `loomrecipe` flows, but this test asserts the loom recipe's Bouncer budget routes to a block.
  - D4's escalation and review-budget flow is where it should land. The record does not say whether its assertion is loom's wiring (keep) or shed's rule (delete).
  - Fix: D5 should say that an assertion on the shipped recipe's declared target or budget stays in the flows, and only the generic routing mechanics go.

**Held**

- **D1** (case: `loomcli`, which is mostly a fold): met. The earlier commits moved its rules, and D4 and D5 carry the fold.
- **D2** (case: `planglyph`'s git failure mapping): met. The error goes into a pure classifier with `tier0` rows, and D4's hostile-git test keeps one exec per shape.
- **D3** (case: the `burlerengine` rig): met. `fakeShuttle` and the profile fixtures go into one support file, and no new stand-in kind appears.
- **D4** (case: `planglyph`'s eight `tier1` tests becoming two): met.
- **D4** (case: `builderCallCap` set to the count left): met. A cap equal to the count fails on one more site.
- **D5** (case: `TestValidate_GoldenFixture_ZeroFindings`): met. It stays, as `PATTERN-sole-parsers` names it.
- **D7** (case: a D2 row in a `tier0` file): met. It does not call the exec its rule was split from.
- **D8** (case: a dated research report that names a deleted `resume_test` test): met. The report stays, and backgrounds follow the cut.

**Tool calls:** none made.
