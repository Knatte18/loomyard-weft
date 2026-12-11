---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: lens:code-scope
    location: internal/landingshed/finalize_narrowing.go#narrowedGate
    summary: The restored up-to-date branch still runs every finalize tier, tiers 1 and 2 included, over the diff when another verify passed the tree, and that verify can be darn-write's scope-own call, so the entry's 'tiers 1 and 2 run over the whole tree again' does not hold on every landing.
    fix: "The board entry asks both for a revert to the state before 5199821a0, which held this branch, and for tiers 1 and 2 to run whole at each landing, which it breaks; the parent rules which holds. Choice (a), the parent keeps the branch: record that ruling and leave the code; then F3's wording fix applies. Choice (b), tiers 1 and 2 always run whole: in internal/landingshed/finalize_narrowing.go#narrowedGate drop the fz.mergedUpToDate case and set gate.tier0Base = fz.mergeInBase whenever fz.mergeInBase != \"\" && gate.keyRunsWhole(finalizeName) && fz.changeTrustsNarrowing(), so tier0 keeps its narrowing and the other tiers run whole; delete verifyGate.passedByAnotherCall, verifyGate.treePasses and its wiring in newVerifyGate (internal/landingshed/verifygate.go), verifytree.PassesOnTree (internal/verifytree/verify.go) and its doc.go line, and the overDiff field and its gateCall case, since each then has no production caller (PATTERN-test-only-code); remove gateslot.DiffCall if a grep then finds no production caller (unverified: only landingshed calls it today); rewrite the up-to-date rows of TestFinalize_NarrowsTheGateToTheDiff to want tier0Narrowed, drop the PassesOnTree assertions in TestVerify_PerCommandRecord, and reword internal/landingshed/doc.go, finalize_narrowing.go's doc, pattern/PATTERN-gate-slot.md's Finalize bullet, the gate template's finalize text, and the gatecli doc.go line 'A landing gate takes it when its merge-in brought no parent commits and another verify passed the same tree' to drop the --diff landing path."
  - id: F2
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/gateslot/tiers.go:177
    summary: Removing gateslot.AdoptGateKey leaves the adopt gate key spelled as a repeated literal in internal/adoptcli/check.go:51 and gateslot's goReadGates, against PATTERN-code-conventions' one named constant rule.
    fix: "In internal/gateslot/tiers.go, after FinalizeGateKey, declare `const AdoptGateKey = \"adopt\"` with the doc comment 'AdoptGateKey is the name of the gate.yaml key of the hub's whole-tree check. An adopt runs it before it holds the hub.' (no board-tidy sentence). Use AdoptGateKey in place of \"adopt\" in goReadGates (tiers.go:212), and set checkGateKey = gateslot.AdoptGateKey in internal/adoptcli/check.go:51, which already imports gateslot."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md
    summary: The summary says the farm rig tests drop upkeep since every landing runs them again, and the study outcome and PATTERN-test-speed say every landing runs every tier whole or still catches a farm-path break, which the kept up-to-date --diff path contradicts.
    fix: "Applies only if F1 is settled by choice (a); under choice (b) the claims hold and nothing changes. Under (a): in _lym/landing/summary.md, reword the farm-rig bullet's reason to 'since every landing that runs tier1 whole runs them again'; in pattern/PATTERN-test-speed.md's farm-rig bullet, replace 'A break of the farm path still stops at landing' with 'A break of the farm path stops at a landing that runs tier1 whole, or whose change reaches internal/gatecli'; in docs/research/README.md's run-time-savings-study entry and docs/research/run-time-savings-study.md's outcome, replace 'so Finalize runs every tier over the whole tree at each landing' with 'so Finalize runs tiers 1 and 2 over the whole tree at each landing whose merge-in brings parent commits'."
---

### [BLOCKING] Finalize still narrows tiers 1 and 2 when the merge-in brought no parent commits

**Location:** `internal/landingshed/finalize_narrowing.go#narrowedGate`

**Issue:** The `fz.mergedUpToDate` case sets `gate.overDiff` once the key has scope all, `passedByAnotherCall` finds any other command's pass of the tree, and the change trusts narrowing.
`passedByAnotherCall` accepts any command but the key's own, a `--`/`--card` selection and red-first, so the darn-write verify qualifies.
That verify has scope `own` and tiers 0 and 1 in this hub's `_bolt/_lym/config/gate.yaml`, while `finalize` lists tiers 0, 1, 2 and 4.
Such a landing therefore runs tiers 1, 2 and 4 over the import-graph reach of the change, and never runs tier 2 whole.
The board entry's operator decision says "a failure the reach analysis misses must stop the landing", and its Change asks "so Finalize's tiers 1 and 2 run over the whole tree again".
The same entry also says "as before 5199821a0" and names `internal/verifytree` among the packages to revert, and `PassesOnTree` serves only this branch, so the diff is a faithful revert of the earlier state.
The entry holds both readings, the commit carries no departure trailer, and the summary does not name the branch as a departure, so the parent must rule.
Every other part of the revert matches `5199821a0^` plus the later `darn-guards` and Slack work (`git diff 5199821a0^ HEAD` over 5199821a0's files).

### [BLOCKING] The adopt gate key is a repeated literal again

**Location:** `internal/gateslot/tiers.go:177`

**Issue:** The diff deletes `gateslot.AdoptGateKey` and writes `"adopt"` in both `internal/adoptcli/check.go:51` (`checkGateKey = "adopt"`) and `goReadGates` in `internal/gateslot/tiers.go:212`.
PATTERN-code-conventions' rule reads "Writing a name or path that can go stale: one named constant, declared once and referenced everywhere, never a repeated literal."
The constant named the key itself, not the tidy stand-in, so dropping the stand-in does not need it gone; only its doc's board-tidy sentences were stand-in text.
The listed constraint wins over a literal revert.

### [MEDIUM] Claims that every landing runs every tier whole

**Location:** `_lym/landing/summary.md`

**Issue:** The summary and commit aff5e5bf say the farm rigs lose `upkeep` "since every landing runs them again".
`pattern/PATTERN-test-speed.md` now says "A break of the farm path still stops at landing", and the study's outcome says "so Finalize runs every tier over the whole tree at each landing".
The rigs are tier1 tests in `internal/gatecli`.
On a landing that takes the `--diff` path of F1, tier1 runs only over the change's reach, and with the `upkeep` marker gone nothing else runs them whole.
The claims hold once F1 is settled by dropping that path; otherwise they need rewording.

## Rejected

- Loosened checks in the changed tests (budget adopt row, dobbydeps tier0 step, tidy two-call row): each checks behaviour the diff removes, the adopt stand-in, so nothing is loosened.
- Leftover half-revert: a grep finds no `AdoptGateKey`, `UpkeepCalls` or `upkeep_calls` left, and every file 5199821a0 touched matches its parent plus later work, bar the `finalize.go` split.
- Merge danger `two-way`: the diff restores an additive flag and stops a tidy call; it changes no record format another binary reads, deletes no data and pushes nothing.
- The `finalize.go` ratchet entry at 1621 matches the file's line count.
