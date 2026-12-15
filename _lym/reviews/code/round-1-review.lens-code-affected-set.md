```yaml
lens: code-affected-set
outcome: reported
```

Task: review what the diff's changes force outside the lines it touches (lens code-affected-set).

**Per change, the set found**

1. **`patternlint.OverviewAt` replaced by `BaseAt` / `Base`**
   - Covered: `PatternBaseReader`, `PlanContext.PatternBase`, `entries_gate.go:185`, `validate.go:358` (type inferred), and the three tests that use it. No reference to `OverviewAt` is left.
2. **`pattern.Headroom` takes `mergedBytes`; new `HeadroomLimit`**
   - Covered: both calls in `patternplan.go`, `lint.go` and `headroom_test.go`. `pattern/doc.go` is updated. The message text is unchanged, so its asserters still hold.
3. **`patternlint.Lint` with a base reads the working tree, not HEAD**
   - Covered: `lintpattern.go` help and flag text, `docs/overview.md`, `patternlint/doc.go`, and the `--base` test step.
   - Covered in behaviour: the verify gate refuses a dirty tree first.
   - Not covered: the doc comment of `NewVerifyGate` (finding 2).
4. **The gate's `pattern` lint step measures from the merge base**
   - Covered: `gatecli/doc.go`, `template.yaml`, `tiers.go`, `PATTERN-gate-slot.md`, `gatefix-body-card.md` and the scope flow test.
   - `gatefix-frame-cold.md` speaks of comments only and stays true. `failurereport_test.go` builds its runs by hand and stays true.
5. **`commentLintBase` renamed to `branchLintBase`; fallback notice printed per step**
   - Covered: its only caller. No old name is left, and I found no test that pins the notice.
6. **`pattern-headroom` and `pattern-card-headroom` use the new limit**
   - Covered: `gates_test.go` rows and the `pattern-headroom` bullet of the spec. `loom-block-plan-format.md:32-33` stays true.
   - Not covered: the `pattern-card-headroom` bullet of the spec (finding 1).
7. **Rules and commits**
   - No PATTERN changes are declared, so none are missing. No `PATTERN.md` entry line is made stale.
   - Both behaviour commits carry a `Root-Cause:` trailer that names the defect fixed. There are no `Pattern-Departure:` trailers.
   - `docs/research/parent-align-worth.md` only records this incident as data. Its recommendation is a different change, so its preamble needs no update.
   - Stencil wording: `gatefix-body-card.md` keeps the `--base` rule for comments and extends it to pattern. Nothing is dropped.

**Findings**

1. **LOW, consistency** — `contracts/specs/loom-plan-checks-spec.md:248`
   - Summary: the `pattern-card-headroom` bullet does not say what the check now measures.
   - Evidence: `internal/loomshed/patternplan.go:152` measures each card from the branch's base and merged size, and flags only a card that grows the overview. It used to measure from the overview the earlier cards leave. The diff added the growth rule to the `pattern-headroom` bullet alone (spec line 243).
   - Example: with a base of 15700 bytes, card 1 cuts to 15500 and card 2 grows to 15600. The bullet reads as a finding on card 2, since its step passes the 15564-byte line, but the check now passes it.
   - Fix: add to the bullet that a card's growth is measured from the same base and limit as `pattern-headroom`, and that a card that does not grow the overview is never flagged.

2. **NIT, consistency** — `internal/loomshed/verifygate.go`, doc comment of `NewVerifyGate` (lines 70 and 75)
   - Summary: it says the headroom lint runs from the merge base "to HEAD", but the lint now reads the working tree.
   - Evidence: `internal/patternlint/lint.go:47` reads the head side with `readOverview(worktree, "")`. The result is the same only because the gate refuses a dirty tree earlier.
   - Fix: say that the headroom lint reads the working tree, which the gate has already found clean.

**Tool calls (3)**

- Search for leftover names and "HEAD" base wording across docs, stencils, `internal` and `pattern`: my context held only the headroom and lint-verb search hits.
- Read `docs/research/parent-align-worth.md`, its index entry and `PATTERN-research-preamble.md`: the study cites this incident, and I had only one line of it.
- Search for other `gitexec.Run` and `rev-list` callers and for guards naming `patternlint`: my context lacked whether a guard or convention covers the new git call. Parsing `rev-list` output outside `gitrepo` has precedent in `internal/websterengine/gitwrap.go:281`.

I created no throwaway repositories.
