---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: "lens:code-correctness"
    location: internal/patternlint/lint.go:126
    summary: "A task filed by `lym beam merge-parent` merges the beam's parent, which its base (the beam) does not hold, so the lint still charges that merge's combined growth to the task."
    fix: "Choose one of two. (a) Accept the gap: in internal/patternlint/doc.go, under `# Merges of the parent`, add a `Bound:` sentence saying that a task merging its parent branch's own parent is still measured against the headroom line, so it must cut the combined growth. (b) Build it: `latestParentMerge` gets only `base` and cannot tell the beam's parent from any other branch, so `Lint` and `BaseAt` must also be told the tip of the beam's parent branch, and `latestParentMerge` must accept a merge whose `parentTip` is an ancestor of either `base` or that tip. Every caller then passes it: `runLints` in internal/gatecli/failurereport.go, `lintPatternCmd` in internal/loomcli/lintpattern.go, `NewVerifyGate` in internal/loomshed/verifygate.go and `PatternBaseReader` in internal/loomshed/patternplan.go. Unverified: which existing reader resolves the beam's own parent branch from inside the task's worktree."
  - id: F2
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: internal/patternlint/lint.go:107
    summary: "`mergedBytes` subtracts the branch's pre-merge excess even when the merge commit no longer holds it, so the lint asks for bytes that are already gone."
    fix: "In `mergedBytes` in internal/patternlint/lint.go, also read the overview at `merge.parentTip` (call it `atParent`) with `readOverview`, returning its error as the reads beside it do. Bound the branch's size by what the merge kept of its own growth: `own := min(len(before), len(atFork)+len(after)-len(atParent))`, then `excess := max(0, own-pattern.HeadroomLimit(atFork, earlierMerged))`. The `min` keeps the documented bound that text a resolution adds is read as the merge's. Extend the function's doc comment to say that only excess the merge still holds is taken off, and say the same in the `Base.MergedBytes` comment. By arithmetic the rows of `lintStepParentMerge` keep their results; run that test to confirm."
  - id: F3
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: contracts/specs/loom-plan-checks-spec.md:248
    summary: "The `pattern-card-headroom` bullet does not say that a card is now measured from the task's merge base and the merged size, so it reads as flagging a card the check passes."
    fix: "In contracts/specs/loom-plan-checks-spec.md, in the `pattern-card-headroom` bullet, after the line `Each card applies its fenced lines, then drops the `removes` entries it is first to name.`, add two lines indented as the bullet's others: `The overview each card leaves is measured as `pattern-headroom` measures it, from the same base and up to the same limit.` and `A card that does not grow the overview is never flagged.`"
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: internal/loomcli/lintfamily_integration_test.go:194
    summary: "The tier1 row `AMergePastTheHardCapFails` builds a repository to check the hard-cap clamp that the tier0 row `a merge left it past the hard cap` of `TestHeadroom` already checks."
    fix: "Delete the row `AMergePastTheHardCapFails` from the table in `lintStepParentMerge` in internal/loomcli/lintfamily_integration_test.go. The clamp sits in `pattern.HeadroomLimit`, and the row `a merge left it past the hard cap` in internal/pattern/headroom_test.go asserts it with the exact message; the other rows still cover reading the merged size from git. Unverified: that the `TestHeadroom` row fails when the `min(mergedBytes, MaxOverviewBytes)` clamp is removed; check it by reading the row. In the `## Tests` section of _lym/landing/summary.md, drop `and a merge past the hard cap` from the list of that test's cases and join the remaining cases with `and`."
  - id: F5
    severity: NIT
    class: consistency
    origin: "lens:code-affected-set"
    location: internal/loomshed/verifygate.go:70
    summary: "The doc comment of `NewVerifyGate` says in two places that the headroom lint runs to HEAD, while the lint now reads the working tree."
    fix: "In the doc comment of `NewVerifyGate` in internal/loomshed/verifygate.go, keep the two sentences that say the lints run from the merge base to HEAD, at lines 70 and 75, and add after the one at line 70: `The headroom lint reads the working tree, which equals HEAD here since a dirty tree fails before any lint.`"
---

The diff does what the goal asks for an ordinary task.
The issue's own case passes: the merge raises the limit to 15731 bytes, and growth after the merge is still a finding.
The gate's `pattern` step and the verify gate read their base from the same sources in the same order.

Checks run on this tree:

- `lym gate test --tier 0` over `internal/pattern`, `internal/patternlint` and `internal/loomshed` exits 0.
- `TestLintVerbs_OverPlainRepositories` passes at tier1.
- `lym loom lint-pattern --base 16a933a1f` passes with the installed `lym`, which may not be built from this branch.

### [MEDIUM] A beam's merge task is still charged the merge's growth

**Location:** internal/patternlint/lint.go:126

**Issue:** `latestParentMerge` counts a merge as the parent's only when `base` holds the merged commit.
A task filed by `lym beam merge-parent` forks from the beam, and its body tells it to merge the beam's parent branch (`internal/beamcli/mergeparent.go`, `mergeParentBody`).
Its base is the merge base with the beam, which lacks the merged commit, so `MergedBytes` is 0.
With the beam and its parent each 150 bytes up from 200 under the line, the lint says "cut 100 bytes" though neither side passed the line.
That is the issue's failure on the one task kind whose whole change is a parent merge.
The fork confirmed the ancestry in a throwaway repository; nobody ran the lint on that shape.
The gap is older than this diff, and the change description states the rule that causes it without naming this case.

### [LOW] Pre-merge excess is charged after the merge dropped it

**Location:** internal/patternlint/lint.go:107

**Issue:** `excess` comes from the branch's size before the merge and is always subtracted from the merged size.
Take a fork point 200 bytes under the line, a branch that adds 250 and a parent that adds 150.
If the conflict resolution cuts the branch's 50 excess bytes, the merge leaves the overview 150 over the line.
The limit becomes 100 over, so the lint asks for 50 bytes that are already cut.
The same happens when the branch's text partly repeats the parent's, as after a cherry-pick.
Both cases are worked by arithmetic, not run.

### [LOW] The card headroom check's spec entry lacks its new measure

**Location:** contracts/specs/loom-plan-checks-spec.md:248

**Issue:** `cardHeadroomFindings` now measures each card from the branch's base and merged size, and flags only a card that grows the overview.
The diff states the new measure in the `pattern-headroom` bullet alone.
With a base of 15700 bytes, a card that cuts to 15500 and a later card that grows to 15600, the bullet reads as a finding on the later card, and the check passes it.

### [LOW] A repository test repeats a unit row

**Location:** internal/loomcli/lintfamily_integration_test.go:194

**Issue:** `AMergePastTheHardCapFails` builds a git repository to reach the clamp in `pattern.HeadroomLimit`.
The diff's own `TestHeadroom` row `a merge left it past the hard cap` covers that clamp at tier0 with an exact message.
The path from git to the merged size is already covered by the table's other rows.

### [NIT] The verify gate's comment says the headroom lint reads HEAD

**Location:** internal/loomshed/verifygate.go:70

**Issue:** `patternlint.Lint` now reads the working tree when given a base.
The gate's verdict is the same only because it refuses a dirty tree first, which the comment does not connect to the lint.

## Rejected

- Plain and `--tier` calls of `lym gate test` still run no headroom lint (lens code-scope, LOW): the goal asks for the same base comparison, which the lint step now makes. Which keys run the step is configuration the goal does not mention, and the change description already speaks of the `pattern` lint step alone.
