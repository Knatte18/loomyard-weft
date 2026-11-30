```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's stencil changes force outside the lines it touches.

**The affected set, change by change**

1. `burler-review-format.md`: a fix that needs a parent record (`No test seam` / `No bug fixed`) is raised as class `decision` and reaches the parent.
   - `fixWork` / `routedDecisionsLine` (`internal/burlerengine/prompt.go:244-278`): routed decisions are not fixer work. Covered, consistent.
   - `BurlerFixProducer.sendDecisionFindings` (`internal/shedadapters/burlerfix.go`): its notice says "record each call with lym loom decision add". Covered, correct for open-scope segments.
   - Code-Review segment: `jacquard-recipe.yaml:405-412` sets `escalate_decisions: true` and `scope_closed: true`, so the finding goes through Bouncer `escalateDecision` → `answerRoute`. **Not covered: the text is left wrong (F1).**
   - `jacquard-recipe.yaml:409-411` comment: says the escalation is answered "never by a decision-record entry". Left wrong (F1).
   - `lym loom decision add` help (`internal/loomcli/decision.go:2161-2164`) and `docs/overview.md:1263-1265`: both state the bug-entry exception. Consistent with the diff.
   - `burler-template-fixer.md:58`: the single flag channel is unchanged. Consistent.
2. `burler-review-format.md`: a fix that moves, widens or drops an assertion names the fact as unverified.
   - `burler-step-fix.md:30-31` (the existing unverified-fact rule): covered.
3. `burler-step-fix.md`: a fix-key part that asks for a message is deferred.
   - Fixer-report dispositions (`fixerreport.go`, `deferred` with a reason) and the parent ruling rule's flag: consistent.
4. `burler-step-fix.md`: the red-check rule.
   - `fix_scope_rules`, source variant: consistent, since it restores before the commit.
   - `fix_scope_rules`, overlay variant (`prompt.go:372-380`): "you run no git commands at all". **Left contradicted (F2).**
   - The `self_check` marker and `burler-fix-self-check.md`: ordering is unaffected. Consistent.
   - The `lym gate test` form matches the CLI (`-- &lt;filter&gt;`) and `burler-template-fixer.md:41-52`. Consistent.
   - The stencil's leading comment was updated. Covered.
   - `contracts/stencils/stencils.go` embed: no new file. No change needed.
5. Commit messages over the range: one commit, `5fc66041e`.
   - No `Root-Cause:` trailer, though the record is a bug entry and carries a `No test seam` added entry (F3).
   - No `Pattern-Departure:` and no `Loosened-Check:` trailer, and none needed.
   - Declared PATTERN changes: the directive declares none, so there is nothing to land.

**Findings**

- **F1** — MEDIUM, consistency
  - Location: `internal/shedadapters/bouncerdecision.go:327` (`answerRoute`).
  - Summary: in Code-Review, a `decision` finding asking for a `No test seam` / `No bug fixed` record now escalates through the closed-scope `answerRoute`. That route tells the parent "no decision enters the record, and `lym loom decision add` refuses" and to file a board note. `decision add` still takes exactly those bug entries, so the new routing reaches the parent with wrong directions.
  - Evidence: `bouncerdecision.go:336-338`; `jacquard-recipe.yaml:409-411`; `decision.go:2161-2164`; `docs/overview.md:1265`.
  - Fix: in the closed-scope branch of `answerRoute`, name the exception: a `bug` entry's `No test seam` or `No bug fixed` record that changes nothing else is still recorded with `lym loom decision add`. Correct the jacquard-recipe comment the same way.
- **F2** — LOW, consistency
  - Location: `contracts/stencils/burler/burler-step-fix.md:65`.
  - Summary: red-check step 3 orders a `git diff` check "before you commit". The overlay variant of `fix_scope_rules` tells the fixer to run no git commands and never to commit, so an overlay round that changes a test gets contradictory orders.
  - Evidence: `internal/burlerengine/prompt.go:372-380`.
  - Fix: word step 3 so the check holds without git where the write surface forbids it. For example, "restore the code and check that only your intended changes remain (with `git diff` where your write surface lets you run git), before the round's commit."
- **F3** — MEDIUM, consistency
  - Location: commit `5fc66041e` (range `bf67eead8..HEAD`).
  - Summary: the record is a bug entry (it carries a `No test seam` added entry) and asks to fix two defects, but no commit in the range carries a `Root-Cause:` trailer.
  - Evidence: `git log` over the range; `_lym/discussion/decision-record.md:74`.
  - Fix: the fixer's next commit carries a `Root-Cause:` trailer naming each defect. One: the review format let a fix key prescribe a message the fixer seat forbids. Two: the fix step never required a changed test to be shown failing with its covered code broken.

**Tool calls**

1. grep across the repo for files naming the changed stencils or "red-check": the manifest had no reverse index of readers.
2. grep of the self-check stencil, the fix-check rubric, the friction review-fix directive and `doc.go`: checked whether stencils rendered beside the fix step restate the changed rules.
3. grep of `contracts/specs` and the docs for fixer and review-format descriptions: checked for a spec that must change with the stencils.
4. grep of `docs/overview.md` and the other stencils for fixer text and red-check wording: checked for duplicated rules.
5. Read `docs/overview.md:1255-1272` and `decision.go:2155-2170`: confirmed the closed-scope bug-entry exception that the Bouncer's answer route contradicts.
