---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md:3
    summary: The change acts on the 2026-12-10 test-speed study, which the record cites for D2, D3 and D5, but updates neither the report's yaml preamble nor its index entry, whose outcome still says the parent push became four parallel flows and the single-seam tests share family templates.
    fix: "In docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md, rewrite the preamble's `outcome` (status stays `acted-on`) so it states what this change makes of the loomcli ranks: the tests copy one registered template per hub shape through one copy helper that ends the processes a copy's verbs leave; the queue keeps four flows and parent push two, their dropped cases held by new tier0 rows in internal/landingshed and internal/runpusher; the rules of wiring.go, landingdeps.go, aheadwiring.go and pawlwiring.go moved to internal/loomcore with tier0 rows; and the change description's whole-package tier1 figure, 15,788 git calls before and 8,735 after. Drop the now-false clauses about four parallel parent push flows and per-family templates. Make the same edit to the study's index entry outcome in docs/research/README.md (the `test-speed-deep-analysis-2026-12-10` item near line 571); its outcome opens with no status word, since the study is acted-on. Leave the rest of the report as it is, per PATTERN-research-preamble."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/loomcli/readsfamily_beamhub_test.go#TestReadsFamily_OverTheBeamHub
    summary: Steps whose rule no loomcore, landingshed or runpusher row decides were deleted with no other test holding them and no Loosened-Check trailer, though D5 and D9 license dropping only the steps a core row decides.
    fix: "For each assertion below, restore one step that enters as D9 says, or move the rule into an internal/loomcore function with a tier0 row. Each was deleted with no test left holding it. (1) The decision verb's receivers: a project record reaches the beam and every member pair, and a task record only the target's own runs. The old decisionReceivers/memberPairs step in readsfamily_beamhub_test.go held this; drive it through the `liveStrands` field of the deps newDecisionDeps builds (decision.go near line 1848) over the beam hub copy, which already adds beamMember. (2) The pull request record's commit-and-push: a written record commits and is pushed to origin's records branch, a removal commits, a clean call commits nothing, and a commit inside a tent stays local. The old CommitRecordCommitsTheRunsRecordAndPushesEachCommit step held this; drive it through the PullRequest.CommitRecord seam of seamDeps or pullRequestDepsGuardedBy in readsfamily_landing_test.go. (3) output-paths: a strand reads its own run alone, a worktree with no run is refused naming `no agent run is in progress`, and a strand whose record does not read is refused. The old wiringOutputPaths rows held this; restore those rows through the cobra verb in wiringfamily_backendhub_test.go. (4) withRiskBudget's committed-change reads in riskbudget.go: Markdown-only ranks low, a moved file ranks by both paths, an unreadable change, a standalone run and a profile with no block for the recipe keep the layered budget, and a negative or former-name profile block is refused naming its key and way forward. loomcore's riskbudget rows cover only UnknownRiskProfile and RiskCapsRefusal. (5) runOwnerVerdict with both origins unreachable reads the local board's owner, and (6) pairSlugOf answers the pair's slug and none for the prime. Neither has any test left. Where a step stays dropped, add a `Loosened-Check:` trailer on a new commit naming the dropped assertion and its measured cause, the family's git calls before and after from the change description. Unverified: that each restored step fails once the code it covers is broken."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: internal/loomcli/wiringfamily_treescope_test.go#wiringTreeScope
    summary: The doc comment says the hub-wide darn.yaml is read afresh at every call, but the step seeds darn.yaml once and never changes it between calls, so nothing it runs checks that claim.
    fix: Delete the line `// The hub-wide darn.yaml is read afresh at every call.` from wiringTreeScope's doc comment, or add a step that rewrites darn.yaml's tree_scope after the first assertScoped and asserts the wired VerifyTreeScope answer follows it.
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: internal/loomcli/wiring.go#statusCommitPathspec
    summary: Two doc comments the diff writes describe their symbol in terms of another named symbol, against scribe's self-contained rule.
    fix: "In wiring.go, replace statusCommitPathspec's line `// The choice of paths is loomcore.StatusCommitPathspec's.` with a standalone statement such as `// It stages the status file and each record that is present, in a fixed order.` In pawlwiring.go, reword landingDobbyStartCommand's first line `returns the command that starts the dobby landingDobbyWorktree names for the beam slug` to name the dobby by what it is: the command that starts the dobby asking the landing of the beam slug, `lym beam start root` for the prime's."
---

### [BLOCKING] Research study acted on without its preamble and index entry

**Location:** `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md:3`, `docs/research/README.md:571`

**Issue:** The decision record's rationales for D2, D3 and D5 rest on the 2026-12-10 study: its counts of template builds, the queue family's decisions proved a second time through the verb, and the decision core left in three wiring seams. This diff acts on those findings.
PATTERN-research-preamble says a change that acts on a study updates the report's preamble and its index entry in the same change.
Neither is touched. Both outcomes now state things the diff makes false: "The parent push flow became four parallel flows over copies of the four-pair template" (the diff leaves two flows), and the per-family registered templates (the diff folds them into one per hub shape).
A listed constraint is violated, so this is BLOCKING.

### [MEDIUM] Dropped steps with no core row and no Loosened-Check trailer

**Location:** `internal/loomcli/readsfamily_beamhub_test.go#TestReadsFamily_OverTheBeamHub` and the other test files the fix names

**Issue:** D5 asks the reads and wiring families to keep one step per seam kind and drop every step a core row now decides; D9 deletes a test whose rule a core row decides.
Several deleted assertions are held by no core row and by no other test:
- the decision receivers: `decisionReceivers` and `memberPairs` in `projectrecord.go:216,247` are now called by no test;
- the pull request record's commit and push, including its tent branch: no test calls `CommitRecord`;
- the `output-paths` strand and refusal rows: no test holds the `no agent run is in progress` text;
- `withRiskBudget`'s committed-change branches;
- `runOwnerVerdict`'s unreachable-origin rows;
- `pairSlugOf`.

The range carries no trailer at all (`git log --format=%(trailers)` is empty), so the rubric's loosened-check rule applies.
Per the test-economy rule a single missing case is never BLOCKING, so this is MEDIUM.
The pattern recurs across the families, so it is raised once, about the method.

### [LOW] Tree-scope step's doc claims a re-read it never checks

**Location:** `internal/loomcli/wiringfamily_treescope_test.go#wiringTreeScope`

**Issue:** The old test reseeded darn.yaml between calls to pin that the seam reads it afresh. The new step seeds it once, before both assertions. Its doc comment still states the afresh read as something the step covers.

### [LOW] Doc comments lean on another named symbol

**Location:** `internal/loomcli/wiring.go#statusCommitPathspec`, `internal/loomcli/pawlwiring.go#landingDobbyStartCommand`

**Issue:** "The choice of paths is loomcore.StatusCommitPathspec's." and "the dobby landingDobbyWorktree names" are each correct only to a reader who knows the other symbol. Scribe's self-contained rule forbids that in a doc comment.

## Rejected

- code-scope finding 1, the tier1 baseline not set and tier2 not lowered: a package's cost baseline is hub gate state (`package_costs`, `internal/gatecli/doc.go:884`), written by gate runs and not by any tracked file, so no change to the diff can carry it. The description's "No package cost baseline is raised" is the statement D10 asks for.
- code-scope finding 2, the ticker receive instead of a select: `internal/testkit/costkit/costkit.go:14` says "A wait on a timer inside a select or a channel receive is no sleep and goes uncounted". A bare receive on the ticker therefore meets D2's purpose, and the Goal's select wording sets no further requirement.
- code-scope finding 3, the commit subjects, notices and ref names moved to loomcore: D5's list is "such as", the record's Constraints anticipate refusal and notice texts moving into loomcore with their words, and the moves serve the goal's shrinking of the ratchet-listed files. The answer key does not forbid them, and they change no behaviour.
