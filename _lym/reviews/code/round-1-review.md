---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/landingshed/verifygate.go#gotoResumeStep
    summary: gotoResumeStep repeats the goto-and-resume wording that the gotoResumeWayForward constant in finalize_dirtyparent.go already holds, breaking PATTERN-code-conventions' one-named-constant rule
    fix: "In package landingshed, keep one source for the wording. Change gotoResumeStep in internal/landingshed/verifygate.go to return fmt.Sprintf(`\"lym loom goto --to %s\" and \"lym loom resume\" in the task worktree`, row), without the leading `run `, and update its doc comment. In verdict, pass `\"run \" + gotoResumeStep(producer)` to result.BudgetAdviceReturning so the landing text stays word for word what verifygate_test.go asserts. In internal/landingshed/finalize_dirtyparent.go, delete the gotoResumeWayForward constant and replace each of its uses (DirtyParentRefusal, the AlreadyInProgress, DetachedHead and NotSynced branches of dirtyParentReason, and parkedMergeWayForward) with gotoResumeStep(finalizeName). The dirty-parent texts stay byte-identical, since the constant's value equals gotoResumeStep(finalizeName) without `run `."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:16
    summary: The change description says a budget-only failure of Publish's verify halts with --to Publish, but every production caller of verifyGate.verdict passes finalizeName, and no Publish row reaches it
    fix: "In _lym/landing/summary.md, under `## What changes`, replace `A budget-only failure of a landing row's verify (Finalize, Publish) halts the row.` with `A budget-only failure of Finalize's landing verify halts the row.`. Under `## Design decisions`, replace `So a Publish halt names \"--to Publish\", and a Finalize halt names \"--to Finalize\".` with `Every caller passes Finalize, so the halt names \"--to Finalize\".`, keeping the file's existing backtick quoting of the flags."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "The blast radius says landingshed, but the diff also changes what burlerengine's fix half hands to the fixer and halt on a terminal stop, so the call covers less than the diff can break"
    fix: "In _lym/landing/summary.md, `## Merge danger`, replace `**Blast radius:** landingshed` with `**Blast radius:** gate`. That word covers the landing gate's halt text, the fix half's gate findings and the shared verifytree advice the diff changes."
---

### [BLOCKING] The goto-and-resume wording is now held as two separate literals

**Location:** `internal/landingshed/verifygate.go:640-643` (`gotoResumeStep`), against `internal/landingshed/finalize_dirtyparent.go:19-20` (`gotoResumeWayForward`).

**Issue:**
`gotoResumeStep` builds `run "lym loom goto --to %s" and "lym loom resume" in the task worktree`.
The same package already holds `gotoResumeWayForward`, whose value is `"lym loom goto --to Finalize" and "lym loom resume" in the task worktree`.
The verb names and the wording now live in two literals, and every production caller passes `finalizeName`, so both render the same text.
A later rename of either verb, or a reword, would leave one of them stale.
`PATTERN-code-conventions` ("Named constants") requires a name that can go stale to be "one named constant, declared once and referenced everywhere, never a repeated literal".
The change description says the landing text follows the dirty-parent messages, but the code copies their wording instead of sharing it.
Under the constraints section, a violation of a listed PATTERN rule is BLOCKING.

### [LOW] The change description claims a Publish row the code does not have

**Location:** `_lym/landing/summary.md`, `## What changes` and `## Design decisions`.

**Issue:**
The description says the landing halt covers "Finalize, Publish" and that "a Publish halt names `--to Publish`".
`verifyGate.verdict` is reached from `finalize_batch.go:677`, and `checkResult` from `finalize_batch.go:695`, `finalize_preverify.go:201` and `fixerrun.go:468`.
`fixerrun.go` runs only with `finalizeName` (`finalize.go:1229`).
A grep for `"Publish"` in `internal/landingshed` finds it only in test files.
The diff does not bear out the claim.

### [LOW] The merge danger's blast radius leaves out burlerengine

**Location:** `_lym/landing/summary.md`, `## Merge danger`.

**Issue:**
The diff changes `burlerengine.repairReportBeforeGate`: a terminal stop's findings, and so the text of the Code-Burler-Fix halt that carries them, no longer include the rewrite instruction.
It also adds `verifytree.Result.BudgetAdviceReturning`, a new exported method in a package shared by several engines.
`**Blast radius:** landingshed` names only one of the areas the diff can break.
The `two-way` door is sound: the diff changes only message text and a test.
It changes no record or board format, no config meaning, deletes no data and pushes nothing.

## Rejected

- lens:code-scope LOW, `internal/shedadapters/burlerfix.go:549`, "one halt kind" not unified across Code-Burler-Fix and Finalize. Rejected. The ask's complaint is that one cause produced a chain of halts of three kinds through the bounce loop. With the existing terminal gate (`loomshed/verifygate.go:255`) and the fix row's halt on a terminal stop (`haltOnTerminalGate`), a budget-only failure now halts once, at the first row that sees it. A sighting at Finalize after the parent merge is a different gate run over a different tree, not the same failure carried through a loop. The lens itself reads the ask as met.
- The pr-review gate's budget-only halt (`landingshed/verifygate.go:560`) still ends in "then resume it". No finding. The Goal asks only for Finalize's way forward, and a resume reruns PR-Review at the row it halted on.
- The new landing text hard-codes the loom verbs although batten runs set `GotoVerb` to `lym shed goto`. No finding. `env.GotoVerb` reaches only the BurlerFix entry, and the Finalize row's dirty-parent messages already use the loom verbs. The change description states the limit.
- The new `fix_test.go` case compares `GateResult` with `!=`. Not a defect: `GateResult` is comparable by design (`shuttleengine/gate.go:55-56`), and the case fails against the code as it stood before the change.

## Focus departures

None. Each focus entry was driven:
- Scope coverage was settled by the existing code: the terminal gate and the fix-row halt, and `gatecli.judgeBudget`'s exemption of untouched packages.
- Terminal is set on every path to Code-Burler-Fix through `loomshed/verifygate.go:255`.
- The `--to` target is `finalizeName` on every caller. Other `BudgetAdvice` callers are not landing rows, bar the pr-review gate (see Rejected).
- The advice reads as one sentence.
- The tests check what they say.
- The comments match the code.
