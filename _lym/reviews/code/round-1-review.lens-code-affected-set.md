```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I traced the callers, tests, docs, stencils and rule documents it affects and checked whether the diff left any of them wrong.

**What each change affects**

- **`dirtyResult` message change (`internal/loomshed/verifygate.go:267`).** Callers: `verifygate.go:131,206,238` and `internal/loomshed/redfirstgate.go:212`. No test asserts the old text `so the verify command did not run`; the only other copy of that text is `internal/webstercli/verify.go:93`, which is a separate message and unaffected. For the red-first gate, the new wording "ran no lint and no verify command" is still true. Covered.
- **Dirty check before the lints (`NewVerifyGate`).**
  - The file header and the doc comment were both updated to state the order. Covered.
  - `pattern/PATTERN-gate-slot.md:63-66` and `:105-116` say nothing about the order and are still accurate. Covered.
  - The `clean` gate notes in the darn, jacquard and sampler recipes are still accurate. Covered.
- **`commentLintFindings(findings, base)` signature.** It has one caller, `verifygate.go:166`, which was updated. Covered.
- **`runLints(..., commentBase)` signature.** Callers `run.go:95,218` and the two calls in `failurereport_integration_test.go` were all updated. Covered.
- **What a gate key's `comments` lint means (now from the parent merge base, not HEAD).**
  - The `internal/gatecli/doc.go` "Lint steps" section was updated. Covered.
  - The `--help` text in `internal/loomcli/lintcomments.go:31-35` is still accurate. Covered.
  - `pattern/PATTERN-gate-slot.md:65` is still accurate. Covered.
  - `internal/gateslot/template.yaml:31` still says lints run "against HEAD". **Not covered** (F1).
- **New `time_budget` marker in `gatefix-frame-cold.md`.**
  - The frame's header comment and `contracts/stencils/markers_test.go` were updated. Covered.
  - All four `RenderPrompt` callers pass `Timeout`. Covered.
- **`webster-body-verify-fix.md` commit and time-budget rules.**
  - Read by the cold fixer: covered.
  - Also read by the fork fixer, whose prefix `webster-prefix-verify-fix-fork.md` states no time budget. **Not covered** (F2).
- **`gatefix-body-darn.md` rules.** Only the darn cold fixer reads this body. Covered.
- **Declared PATTERN changes.** My directive declares none, so there is nothing to check.
- **Commit messages and departures.** The range has no `Pattern-Departure:` trailer. The `Root-Cause:` trailer names the ordering defect that the diff removes. Covered.

**Findings**

- **F1** — MEDIUM, consistency, `internal/gateslot/template.yaml:31`.
  - The template comment still says a key's lints all run "after the tiers against HEAD".
  - After this diff, the `comments` step lints from the merge base with the pair's parent branch and reads the branch's committed comments too (evidence: `internal/gatecli/run.go:95,218` and the new `commentLintBase` in `internal/gatecli/failurereport.go`).
  - The diff updated the matching `internal/gatecli/doc.go` text but left this template stale.
  - Fix: say that `comments` lints from the parent merge base inside a hub, and from HEAD otherwise, while `pattern` and `tiers` lint against HEAD.
- **F2** — LOW, consistency, `contracts/stencils/webster/webster-body-verify-fix.md:41`.
  - The new rule says "a fix left uncommitted when your time budget runs out is lost to it".
  - The body is shared with the fork fixer (its header comment, lines 1-2, says so). The fork's prefix (`contracts/stencils/webster/webster-prefix-verify-fix-fork.md`) states no time budget, so for the fork "your time budget" points at nothing.
  - Fix: word the reason so it holds without a stated budget, for example "a fix left uncommitted when your turn ends is lost to it".

No throwaway repositories were created.

Tool calls:
1. Grep for assertions of the old dirty message, other callers of `runLints`, `commentLintFindings` and `dirtyResult`, and docs saying lints run "against HEAD". My context had no search for these.
2. `internal/loomshed/redfirstgate.go:200-220` and the order statements in `pattern/PATTERN-gate-slot.md`. The red-first caller of `dirtyResult` was outside the manifest.
3. `contracts/stencils/webster/webster-prefix-verify-fix-fork.md`. The manifest only grepped it, and I needed to know whether the fork is told a time budget.
