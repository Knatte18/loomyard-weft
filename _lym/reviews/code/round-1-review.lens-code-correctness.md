```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness — each function or branch the diff adds or changes, run with one concrete input.

**List**

- `parentdirective.render`, empty `parentName`: returns `readStripped(none)`, the same as before. Correct.
- `parentdirective.Directive("ab:cd:darn", false)`: reads the ban, reads the run-parent block, then fills `"Trust no other session's message." + "\n\n" + block` and the stencil's trailing newline. The output is byte-for-byte the old text, since the block is the old trailing passage with its newlines trimmed. Correct.
- `parentdirective.Ask("ab:cd:darn")`: the run-parent block is `""`, an optional marker, so it fills to `"...message.\n"` with no blank line left behind. Correct.
- `render` with the run-parent stencil missing: `readStripped` returns `parentdirective: stencilstore: read stencil "parent-directive-run-parent" ...`, and the error names the stencil. Correct.
- `seatengine.seatValues`, three branches:
  - Lead, `ParentForm` zero: `Directive(geom.ParentName, table.Interactive)`, the same as before.
  - Assistant: `Directive("", false)`, the same as before.
  - Advisor: `Directive(names[leadName], false)`, the same as before.
  - Correct.
- `leadParentDirective`: Ask and HandBack each take their own branch, and an unknown form value falls back to Directive. Correct.
- `darnengine.conditionalPassage`:
  - `on=false`: returns `""` with no read.
  - `on=true` with the stencil present: returns `"\n\n"+trimmed body`.
  - `on=true` with the stencil missing: the error comes back wrapped as `darn: DarnTable: ... passage`.
  - Correct.
- `darn-template-write`, both passages off: `body.{{.sealed_expectation}}{{.bug_entry}}\n\n{{template ...}}` renders as `body.\n\n{{template ...}}`.
- `darn-template-write`, both on: renders as `body.\n\n## The sealed expectation…on demand.\n\n## A bug entry…reads this line.\n\n{{template ...}}`, the old layout.
- Both values are in `Optional`. Correct.
- `expectationSealed`:
  - Absent file (`ErrNotExist`): returns false. Correct.
  - Present file: returns true. Correct.
  - Stat failure other than `ErrNotExist`: wrapped error that names the path. Correct.
  - The path is `driftengine.NewPaths(location.AnchorPath()).Expected`, the same root the drift rows use (`internal/loomcli/driftwiring.go:102,126`). Drift-Expect precedes Darn-Write in `contracts/recipes/darn-recipe.yaml:96,106`. Correct.
- `wireDarn`, `entryLabels` returns no entry: labels are nil, so `BugEntry` is false. Correct.
- `wireDarn`, the board fails to open: the error comes back wrapped. At Preflight the way forward it carries is wrong; see finding 1.
- `wireDarn` at Preflight: `ExpectationSealed` is always false. See finding 2.
- `pattern.Directive(RoleFixer)`, PATTERN active: reads `pattern-directive-fixer`. `fillDirective` passes a value for the unused `pattern_overview` marker, as the judge already did. Correct.
- `pattern.Directive(RoleFixer)`, PATTERN inactive: the overview is empty, so it returns `""`. Correct.
- `gatefixer.RenderPrompt`, `mergeresolve.RenderConflictPrompt` and the Bouncer seed, judge and verify passes:
  - Empty parent: HandBack renders the no-parent variant.
  - Named parent: HandBack renders the hand-back variant.
  - Correct.
- `weaverengine.RenderBatchPrompt`: Ask with an empty parent renders the no-parent variant. Correct.
- `landingshed.soloSession.table`: `parentForm` reaches `Table.ParentForm`. Its zero value is `ParentRunParent` for the other solo sessions, so they are unchanged. Describe and the fixer use Ask, and the fix review uses HandBack. Correct.
- `burlerengine` review and fix tables: `ParentAsk`. Correct.
- `claudeengine.buildSettings`: the `IncludeGitInstructions` zero value without `omitempty` always writes `"includeGitInstructions": false`. The golden shows the key added in all 16 combinations, and `buildOpenSettings` is untouched. Correct.

**Findings**

1. **LOW, design, `internal/loomcli/darnwiring.go:352-355`.** A board read failure now fails the darn writer's table, and Preflight reports it with the wrong way forward.
   - `entryLabels(location)()` failing, for example `boardengine.OpenHub` erroring, aborts the table build.
   - At Preflight, `preflightTableError` (`darnwiring.go:406-412`) appends "way forward: fix the config or model spec it names, then re-step".
   - That way forward is wrong for a board read failure, which is neither config nor model spec.
   - Before the diff, the darn table read no board.
   - Evidence: `darnwiring.go:352-355` and `:406-412`, and `internal/loomcli/wiring.go:574-589`.
2. **LOW, design, `internal/loomcli/darnwiring.go:382-388`.** Preflight's stencils check no longer reaches the sealed-expectation fragment, and it reaches the bug fragment only on a `bug` entry.
   - At Preflight (`darn-recipe.yaml:67`), Drift-Expect (`:96`) has not run, so `expectationSealed` is false.
   - `conditionalPassage` then reads nothing, so a missing `darn-fragment-sealed-expectation` surfaces only at the Darn-Write spawn. So does one refused as a newer board copy, since `stencilstore.Read` has no fallback (`internal/stencilstore/reconcile.go:31-40`).
   - That breaks the promise in `wireDarn`'s doc comment (`darnwiring.go:313-314`): "A stencil newer than the running binary … halts the run at Preflight, before any agent row."
   - Evidence: `darnwiring.go:313-314` and `:356-359`, `internal/darnengine/spec.go` `conditionalPassage`, and `stencilstore/reconcile.go:31-40`.

No throwaway repositories were created.

Tool calls:
1. Read `stencilstore.Read`, the root of `driftengine.NewPaths` and its callers, and the tail of `parentdirective.render`. My context lacked the stencil fallback behaviour, the drift path root and the end of `render`.
2. Read the row order of the darn and sampler recipes and `driftwiring.go:95-135`. My context lacked whether Drift-Expect precedes Darn-Write and how the drift rows resolve the path.
