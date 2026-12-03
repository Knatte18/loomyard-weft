```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. For each function, branch and error path the diff adds or changes, I ran one concrete case, including boundary and failure cases.

**Cases run**

- **`NewVerifyGate`, new dirty check, `internal/loomshed/verifygate.go:126-132`.**
  - `DirtyPaths` fails: it returns a wrapped error, which is correct (the gate's own doc counts a git read failure as an error).
  - Dirty tree `["a/wrapped.go"]`, round form: `dirtyResult` names the path, and no lint or command runs. Correct.
  - Clean tree: the code falls through to the lints as before. Correct.
  - Darn form, tree-scoped diff whose scoped command is empty, dirty tree: before the change it returned a pass without ever reaching `verifytree.Verify`'s dirty check. It now fails as dirty. The verdict changed, but toward what the doc says ("holds the handoff until the worktree is clean"). Correct.
  - Round form with `told == ""` and a dirty tree: it still passes before the dirty check, which is unchanged behaviour and documented. Correct.
  - `runFailedTestsAlone` returning `StatusDirty`: now reachable only if the tree changes between the gate's check and the run. Harmless.
- **`dirtyResult`, new text (`verifygate.go:265-270`).** It is called from the new pre-lint site and from the two `Verify` sites. At a `Verify` site the lints have already passed, so "the gate ran no lint" is slightly inaccurate there. This only affects how the report reads; it is not wrong behaviour.
- **`commentLintFindings(findings, base)` (`verifygate.go:287-298`).**
  - It is only called when `lintBase != ""`, so `base` is never empty. Correct.
  - Round form, `base = pass.Commit`: `lym loom lint-comments --base <pass>` lints the working tree from that commit, which on a clean tree is the same range as `LintCommitRange`. Correct.
- **`runLints` comments branch (`internal/gatecli/failurereport.go:123-135`).**
  - `commentBase = ""` gives `commentlint.Lint(root, "")`, i.e. HEAD, as before, with no `--base` suffix. Correct.
  - `commentBase = "abc"` with findings: the way forward gets the `--base abc` suffix. Correct.
  - Lint error: the run is "could not run" with no suffix, thanks to the `err == nil` guard. Correct.
  - `continue` skips the shared `lintFailedRun` append, so the run is not appended twice. Correct.
- **`commentLintBase` (`failurereport.go:160-173`).**
  - `inHub = false` returns `""`. Correct.
  - No origin record, or no parent branch, returns `""`. Correct.
  - `fabric.MergeBase` fails: the stderr line is printed and it falls back to HEAD. Correct, but see finding 2.
  - After a parent merge whose merged tip the local parent branch does not contain: the base is wrong. This is finding 1.
- **`timeBudgetText`.** 0 → "not set"; -1s → "not set"; 1m → "1 minute"; 25m → "25 minutes"; 90s → "1m30s". Correct.
  - Zero cannot reach it in production: `gate.fixer_timeout_min` must be at least 1 (`gateslot/config.go:503`), weaver's timeout must be greater than 0 (`weaverengine/config.go:95`), and webster's `recovery_timeout_min` must be greater than 0 (`websterengine/config.go:117-128`).
- **Each caller's `PromptInputs.Timeout`.**
  - `loomcli/gatefixer.go`: `in.gate.FixerTimeout()`, the same value as `Spec.Timeout`. Correct.
  - `gatecli/detachfixer.go`: `kit.timeout`, the same value as `Spec.Timeout` and `Await`. Correct.
  - `weaverengine/verify.go`: `FixerTimeoutMin` minutes, the same value as `Spec.Timeout`. Correct.
  - `websterengine/verifyfixer.go`: `RecoveryTimeoutMin` minutes, the same value as `Spec.Timeout` and `FixVerifyAwait`. Correct.
  - Re-attach reuses the strand that already exists, whose prompt was rendered at spawn. Correct.
- **`RenderPrompt` value map.** `time_budget` is set after the body values, so the frame's value wins over a body value with the same key, as the doc says. Correct.

**Findings**

1. **MEDIUM · design · `internal/gatecli/failurereport.go:160-173`.** The `comments` step of `lym gate test --gate <key>` takes its base from `parentMergeBase`, which is the merge base with the local parent branch ref (`internal/gatecli/scope.go:1011-1028`). The loom verify gate's darn form instead uses `taskMergeBase`: the merge base with the parent tip named in the run's merge record. That function's doc gives the reason: "The local parent branch can lag a tip the task merged" (`internal/loomcli/subjects.go:120-127`). After such a merge, the gate key's base is older than the darn gate's base. The step then lints comment lines that came in from the parent's own commits and reports findings the task did not write. The way forward then names a `--base` that differs from the one in the darn gate's findings. So the change does not deliver what both the summary and `doc.go` claim: "the base the darn gate lints from".
2. **LOW · design · `internal/gatecli/run.go:95,218`.** Every `--gate` call evaluates `commentLintBase(location, inHub, request.stderr)` before `runLints`, whether or not the key's `lints` contain `comments`. Every gated call inside a hub therefore reads the origin record and opens fabric. When the merge base cannot be read, a key whose lints have no comments step (for example this hub's `darn-write`) still prints "gate test: lint comments lints only the changes since HEAD…", which describes a step that never runs. The fix is to compute the base only when `slices.Contains(lints, gateslot.LintComments)`.

Throwaway repositories created: none.

Tool calls:
1. `sed` over `internal/gatecli/failurereport.go:40-50,140-195` and `internal/websterengine/config.go:100-130`, to read `lintFailedRun`, the shared tail of `runLints`, and webster's validation of a zero `recovery_timeout_min`. My context had only the diff hunks of `failurereport.go` and only grep lines of webster's config.
