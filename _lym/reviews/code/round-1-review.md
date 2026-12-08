---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/raddle/raddle-template-agent.md:58
    summary: The stencil keeps the cut of a darn part past about eight packages into chained darns beside the new rules that mechanical work is one part and a split files at most three parts, and never says which wins when a tool run spans more than eight packages or chained darns would pass three parts.
    fix: "In the first Step 3 bullet of contracts/stencils/raddle/raddle-template-agent.md, after the sentence ending `cut into chained darns wherever a seam holds.`, add a sentence saying the package cut counts only packages the part edits by hand, never packages a tool only moves files into or out of. In the `File at most three parts.` bullet, add that chained darns the size cut forces count toward the bound, so such a split past three states in `parts_reason` that its parts are cut by size."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/raddleparser/check.go#costLines
    summary: cost-runs passes when any `<N> runs` figure in cost.line equals the part count, so a line whose own run count is wrong passes on a cell's sample count, such as `5 runs ...; the cell rests on 3 runs` for three parts.
    fix: "In costLines in internal/raddleparser/check.go, judge only the first runCountPattern match: replace the slices.ContainsFunc over FindAllStringSubmatch with FindStringSubmatch(line) and set statesRuns to match != nil && match[1] == runs. In contracts/specs/raddle-proposal-spec.md, under `line`, say the run count is the first `<N> runs` the line states; in the stencil's `cost.line` bullet, say to state the run count first. Add a TestCheck row in internal/raddleparser/check_test.go whose cost line is `5 runs; the cell rests on 2 runs` and wants CheckCostRuns."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/orch-role.md:245
    summary: The orch's split-approval text adds the two merge cases but never tells the approver to weigh a split's parts_reason past three parts or the run count and per-run cost in cost.line, the two things the change adds for the approver.
    fix: "In contracts/orchrole/orch-role.md, after the added sentence ending `is split by its steps.`, add: `Weigh the run count and per-run cost the proposal's cost line states, and on a split past three parts, whether its parts_reason shows why each part past the third cannot merge; name a merge where it does not.`"
  - id: F4
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/raddleparser/check.go#partCount
    summary: The parts-over-bound detail renders `why each part past the 3 cannot merge`, where the spec and stencil say `past the third`.
    fix: "In partCount in internal/raddleparser/check.go, change the detail's last clause to `or state in parts_reason why each part past the bound of %d cannot merge into another` and keep the argument partsBound, so the text reads naturally with a digit."
---

### [MEDIUM] Stencil leaves the package cut and the three-part bound unranked against mechanical work

**Location:** contracts/stencils/raddle/raddle-template-agent.md:58

**Issue:** Line 61 keeps "or past about eight packages, cut into chained darns wherever a seam holds", and lines 64-70 add that mechanical work is one part, never split by phase, step or batch of files, and that a split files at most three parts.
The issue's own case, a tool moving one C# project into eight, spans more than eight packages, so the agent can read the kept cut as licence to split the tool run, the split the new rule forbids.
Chained darns forced by the size cut can also pass three parts, and the stencil does not say they need `parts_reason`.
The size rule was reconciled (line 140 counts the tool's lines, not moved lines); the package count was not.

### [LOW] cost-runs accepts any run figure in the cost line

**Location:** internal/raddleparser/check.go#costLines

**Issue:** `statesRuns` is true when any match of `runCountPattern` equals the part count, so a cost line that misstates its own run count passes whenever it also cites another run figure of that value, such as a cost cell's sample count.
The spec at `contracts/specs/raddle-proposal-spec.md:70` asks the line to state the run count; the check admits a line that states a wrong one.
`partSizes` uses the same any-match rule for changed lines, so the weakness matches existing practice, which keeps it LOW.

### [LOW] Orch approval text does not point at the new cost signals

**Location:** contracts/orchrole/orch-role.md:245

**Issue:** Board entry items (3) and (4) put the run count, per-run overhead and the reason for a raised bound before the approver.
The check accepts any non-empty `parts_reason`, so the approver is the one who judges it, yet the approval text names only the two merge cases.

### [NIT] parts-over-bound detail reads "past the 3"

**Location:** internal/raddleparser/check.go#partCount

**Issue:** The `fmt.Sprintf` fills `partsBound` into "each part past the %d", which renders "past the 3".

## Rejected

- A proposal written before this change and not yet approved now fails cost-runs at raddle-approve: the run sits at Raddle-Write, the refusal names `lym loom raddle-propose`, and the agent revises; every Filing-true path (`raddlewiring.go:194`, the board-write re-check) skips both checks, so the summary's filing claim holds.
- Leaving the per-run overhead unchecked: the entry asks that it be stated, and the stencil and spec ask for it; the summary's design note explains why only the run count is checkable.
- A hard-coded `partsBound` of three: it is one named constant, and `parts_reason` is the raise the entry asks for.
- Spec `size` and `darn-over-size` against the new stencil counting rule: the spec says only "changed lines" and never counts moved lines, so the two agree.
- Test economy: the new rows sit in existing tables, each pins an untested branch, and the fixture line `2 runs of two arras parts` matches the fixtures' two arras parts.
- Change description: door `one-way` and blast radius `raddle` cover the new key and the stricter checks on stored and in-flight proposals; its Tests claims match the diff.
