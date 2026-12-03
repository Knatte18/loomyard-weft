---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "runKeyLints in internal/gatecli/failurereport.go prints, at both call sites in run.go, that a key whose lints omit comments checked none and names `lym loom lint-comments --base <base>`; the new TestGateTest_DiffBaseDerivation step pins it with pr-review."
  - id: F2
    status: resolved
    answer: commentLintBase reads the merge record first and takes the merge base with its MergedTip, falling back to parentMergeBase when the record is absent, empty or unreadable, as taskMergeBase does; go vet of internal/gatecli passes, so the landingshed and loomengine imports form no cycle.
  - id: F3
    status: resolved
    answer: The summary's Merge danger reads one-way with blast radius gate.
  - id: F4
    status: resolved
    answer: The template names the merge record's tip, then the parent branch, then HEAD, which matches commentLintBase.
  - id: F5
    status: resolved
    answer: The base is read once per gated call because the line for a key without the comments step needs it too; such a key no longer prints the separate HEAD-only line for a step it never runs.
  - id: F6
    status: resolved
    answer: The webster body now says when your turn ends or your time runs out, which fits the fork fixer too.
  - id: F7
    status: resolved
    answer: Both bodies say to fix the listed failures and any the fixer's own edits caused, then write the reply, so no line stops a fixer before its listed failures.
  - id: F8
    status: resolved
    answer: TestRenderPrompt wants 25 minutes alone.
  - id: F9
    status: open
findings:
  - id: F1
    carries: F9
    severity: LOW
    class: scope
    location: internal/loomshed/verifygate.go:295
    summary: "The parent ruled it in scope, but no gated row's writer prompt names `lym loom lint-comments` with the gate's base yet. The fix site is the writer stencils: contracts/stencils/darn/darn-fragment-make-change-gated.md and the Code-Burler-Fix row's writer stencil. Only the verify gate's comment findings name it, so a writer sees it only after a rejection that already cost an attempt."
    fix: "In contracts/stencils/darn/darn-fragment-make-change-gated.md, in item 6 (commit after each step), add one line telling the writer to check the comments it changed before it commits them with `lym loom lint-comments --base <the merge base of HEAD with the parent tip>`, which lints the working tree from the commit the verify gate lints comments from. Add the same line to contracts/stencils/darn/darn-fragment-make-change.md and to the Code-Burler-Fix row's writer stencil. Unverified: that the burler fixer's stencil is contracts/stencils/burler/burler-step-fix.md, which this review did not read, and whether either darn fragment has a marker that renders the base as a commit; without such a marker, describe the base in words as above. Then drop the change description's design decision that says no writer stencil was changed."
---

### [LOW] Gated rows' writer prompts still do not name `lym loom lint-comments` with the gate's base

**Location:** `internal/loomshed/verifygate.go:295`. The fix goes in the writer stencils `contracts/stencils/darn/darn-fragment-make-change-gated.md`, `contracts/stencils/darn/darn-fragment-make-change.md` and the Code-Burler-Fix writer stencil.
**Issue:** The board entry asks for `lym loom lint-comments`, with the base the gate lints from, in the writer prompts of gated rows.
The parent ruled the round-1 finding in scope.
The diff still delivers the call only in `commentLintFindings`, so a writer learns of it only after a comment-lint rejection has already counted against the attempt budget.
`darn-fragment-make-change-gated.md`, as it stands, does not name `lint-comments`, and the summary's design decision says no writer stencil was changed.

## Focus review

- `runLints` call sites in `internal/gatecli/run.go`: both now go through `runKeyLints`.
  For a key whose `lints` omit `comments`, such as `darn-write` (`{tiers: [0, 1], scope: own, reports: []}`), it prints `--gate "<key>" lints no comments, so this call checked none; check them with \`lym loom lint-comments --base <base>\``.
  The base is read once per gated call; outside a hub `commentLintBase` returns at once.
  Every gated call needs the base, either for the lint or for that line, so this is not a defect.
- `commentLintBase` against `taskMergeBase`: they take the same branches: the merge record's `MergedTip` first; then the parent branch when the record is absent, empty or unreadable (logged at Warn); then `fabric.MergeBase`.
  One difference is deliberate and reported: when the merge base cannot be read, gatecli prints a line and lints from HEAD instead of returning an error.
  `go vet` over `internal/gatecli`, `internal/gatefixer`, `internal/loomshed`, `internal/loomcli`, `internal/weaverengine`, `internal/websterengine` and `contracts/stencils` passes, so the new imports form no cycle.
- Doc and claim consistency: `internal/gatecli/doc.go`'s Lint steps section, the template comment in `internal/gateslot/template.yaml` and `_lym/landing/summary.md` each name the base `commentLintBase` uses, the HEAD fallback and the line for a key without comments.
  A one-way door fits, since the meaning of `lints: [comments]` changes.
- Fixer stencils: the darn body's budget wording renders only behind the cold frame, which states `{{.time_budget}}`.
  Every `RenderPrompt` caller passes the same timeout it gives the spawn: `kit.timeout`, `in.gate.FixerTimeout()`, `FixerTimeoutMin` and `RecoveryTimeoutMin`.
  The shared webster body says "when your turn ends or your time runs out" and cites no figure the fork fixer lacks.
  Neither body tells a fixer to stop before it has fixed its listed failures.

## Rejected

- The dirty-tree check now precedes the darn form's empty tree-scoped pass, so a dirty tree whose scoped command is empty now fails where it once passed.
  This follows from the asked-for "check for a dirty tree before the lints" and is no defect.
- The line for a key without comments also lands in the darn verify gate's own `--gate darn-write` log on stderr.
  It is noise, not a defect.
