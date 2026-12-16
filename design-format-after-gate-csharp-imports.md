# Format after the gate passes, and remove unused C# imports in the same place

`format-after-gate-csharp-imports` · Task · enhancement, gate, dotnet · draft

Depends on: [`peer-ssh-entry-link`](design-peer-ssh-entry-link.md), [`peer-placement-keep-off`](design-peer-placement-keep-off.md), [`fake-farm-end-read-deadline`](design-fake-farm-end-read-deadline.md), [`tented-gate-subdir-no-test`](design-tented-gate-subdir-no-test.md)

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
