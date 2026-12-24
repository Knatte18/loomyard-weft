---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: handler
    location: docs/research/arras-code-perch-yield.md:10
    summary: "The study's preamble outcome says every starting profile runs the Code-Review perch for one round, which this diff makes false; PATTERN-research-preamble may ask for an update that the board entry rules out."
    fix: "Leave docs/research unchanged in this run and defer the finding to the run's parent, since the board entry says docs/research stays as it is. The parent has two choices. Accept the gap: the outcome stays as the record of what was decided on 2026-12-10. Or have the outcome value in the preamble of docs/research/arras-code-perch-yield.md say that darn and sampler rounds climb with the profile again by the operator's decision of 2026-12-25, with status still acted-on; the index entry in docs/research/README.md names no round count and can stay as it is."
---

The diff makes the change the board entry asks for.
The `darn` and `sampler` blocks of all four ladder profiles hold the entry's table,
and the `arras`, `tapestry`, `docs`, `research` and `driver` blocks are unchanged.

`lym gate test --tier 0 --tier 1` over `internal/runprofile`, `internal/configcli`, `internal/hubreconcile` and `internal/loomcli`
passed on this tree: 2181 passed, 0 failed, 4 skipped.
`lym board profiles` still prints 1 and 2 for `solid` and `wide` on this hub.
It reads the hub's own `profiles.yaml`, which the entry leaves to the reconcile after an upgrade.

### [MEDIUM] A study's stated outcome is no longer true

**Location:** `docs/research/arras-code-perch-yield.md:10`

**Issue:** The preamble's `outcome` says that "every starting profile runs the Code-Review perch for one round".
After this diff, `solid` runs two rounds and `wide` three on `darn` and `sampler`.
`PATTERN-research-preamble` says a change that acts on a study, declines it or replaces it updates the report's preamble and index entry in the same change.
This diff undoes part of what was done on the study's recommendation, so the rule can be read to cover it.
The board entry says the opposite for this case: `docs/research` stays as it is, because its reports say what was decided then.

This is where a constraint and the task's scope may conflict.
I do not record it as a BLOCKING violation, because the rule does not name a change that reverses an earlier one,
`acted-on` is still a true status, and the operator's entry settles the directory by name.
The choice belongs to the run's parent.

## Focus answers

- **Template values:** correct for all four profiles, with the other blocks untouched.
- **Text that states the cap:** searches of docs, contracts, stencils, CLI help and code found no other live statement outside `docs/research`.
- **New wording in the header and `doc.go`:** each claim holds against the template.
  `darn` and `sampler` blocks set no review perch but Code-Review,
  every `tapestry` and `arras` block sets one Code-Review round,
  and the plan perch gives `solid` two rounds against `light`'s one.
- **Changed tests:** they still tell apart what their comments say.
  The `lightDarn` and `solidDarn` replacements each match one block.
  In `internal/hubreconcile`, `solidDarnBase` now equals `wide`'s block, but the replacement takes the first match, which is `solid`'s.
  The budgets 0/1, 3/4 and the layered 2/3 are distinct, and so are the profile's hard cap of 4 and the layered 9.
- **Commit messages:** they describe the diff.
  The entry names `internal/loomcli/riskbudget_integration_test.go`, which `2e40ce8b3` had already folded into `wiringfamily_pairbudget_test.go`,
  so changing the latter is no departure.
