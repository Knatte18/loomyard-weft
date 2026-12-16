## Goal

```markdown
Imported from [issue #474](https://github.com/Knatte18/loomyard/issues/474).

## What was seen

The format step runs at two points: before each verify gate, and once a build row is done
(`WithFormatStep` and `WithFormatStepOnDone` in `internal/loomshed/formatgate.go`).

When it runs before a gate and the gate then fails, the agent that fixes the failure works on files lym has rewritten since it read them.
It must read those files again, which costs turns.

On a C# hub the step also leaves unused imports in place.
`dotnet-whitespace` runs `dotnet format whitespace` in folder mode, which loads no project and cannot tell which imports are used.
Making `IDE0005` a build warning or error is no good substitute:
each unused import would then fail a gate and cost an agent turns, for something a tool removes by itself.

## Expected behaviour

1. **The step runs after the gate.**
   Formatting runs once the gate has passed and no agent will edit the files again in that row, not before the gate.
   A failed gate leaves the files as the agent wrote them.
2. **The pass is kept.**
   The gate's pass carries over to the formatted tree, through the formatted-trees record that exists today.
3. **C# gains a step that removes unused imports in the files the branch changed.**
   The command is `dotnet format style --diagnostics IDE0005 --severity info --include <files>`, which ships with the .NET SDK.
   It runs at the same point as formatting.
   It is a step of its own with its own switch, since `sourceformat` is documented as formatters alone, never a lint fix.

## Safety of the import step

Whitespace cannot break a build, but removing an import can:
code that compiles only under a build property or a conditional symbol may need an import the default build does not.

- Build once after the removal, with no test run.
- When the build passes, commit the removal and carry the gate's pass over.
- When it fails, put the files back and add a note. No agent is needed.
- Let the hub name paths the step leaves alone, since the default build does not cover code outside its own configuration.

## Not tested

The `dotnet format style` command has not been run as part of this report.
It loads the project or solution, so it is slower than the whitespace step; its time on a large solution should be measured first.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 1)
  - F2 (class design, severity BLOCKING, open in rounds 1)
  - F3 (class design, severity BLOCKING, open in rounds 1)
  - F4 (class decision, severity MEDIUM, open in rounds 1)
  - dotnet-format-command-departs-from-board-entry (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-cc40e5 -->
- Ruled by arbiter on 2026-12-16, on finding F4, at round 1 at Code-Bouncer of run format-after-gate-csharp-imports: Keep \`--severity hidden\` and the project argument as they are: \`info\` removes nothing at IDE0005's default severity, and a worktree root can hold no project or several, so both serve the entry's goal of removing unused imports in the changed files.
<!-- /lym:ruling arbiter-r1-cc40e5 -->

<!-- lym:ruling parent-36ac91 -->
- Ruled by parent on 2026-12-16, on finding F4: keep --severity hidden and the project argument: IDE0005 is hidden by default, so info removes nothing, and a worktree root can hold no project or several
<!-- /lym:ruling parent-36ac91 -->
