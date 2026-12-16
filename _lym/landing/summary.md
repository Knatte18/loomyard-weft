# Format after the gate passes, and remove unused C# imports there

A run formatted the files its branch changed before each verify gate.
When that gate failed, the agent that fixed the failure worked on files rewritten since it last read them, and had to read them again.
The format step now runs once a row's gates have passed and no agent of the row edits again.
A failed gate leaves the files as the agent wrote them.
The gate's pass still carries over to the formatted tree, through the same formatted-trees record.

C# gains a step that removes unused `using` directives from the files the branch changed, at the same point and just before the formatting.
It is off by default.

## When the format step runs

- `Darn-Write`, the implementer rows, the sampler session and any `MultiLLM` row with a `verify` gate run it once they report Done.
- A fix row with a `verify` gate runs it once it hands on a finished fix.
  Such a row never reports Done: it hands on as a budget-exempt Stuck, while a fix whose gates failed is a counted Stuck and is not formatted.
- On an implementer row the order with the guard pass is swapped: the guard pass and its fixer run first, and the formatting after them.
- The message to the run's parent now reads "the format step left work undone", since it also covers imports.

## The import step

`internal/unusedimports` holds the step.
A language row names its import remover with the new `import_remover` kind, and only the `dotnet` row names one.

- It runs `dotnet format style <project> --diagnostics IDE0005 --severity hidden --include <files>`, once per project that holds a changed file.
- After a removal it runs the hub's `gate.build` once, with no test run.
  A passing build keeps the removal in a commit of its own, and the gate's pass carries over to it.
  A failing build puts the files back and sends a note.
- It also puts back any other tracked file that the tool or the build changed.
- `gate.unused_imports.remove` turns it on, and `gate.unused_imports.leave_paths` names files it leaves alone.
  A pattern ending in a slash covers everything below that directory.

The build runs in a gate slot, through the function a red-first check already used to build a worktree.

## Design decisions

- **`--severity hidden`, not `info`.**
  The request named `--severity info`.
  With the real SDK that command exits 0 and removes nothing, because `IDE0005` is hidden by default.
  With `hidden` the test's unused directive is removed.
- **Off by default.**
  The step loads and restores each project and adds a build, and its time on a large solution has not been measured.
- **No `gate.build`, no removal.**
  Without a build step there is nothing to check a removal with, so the step sends a note and changes nothing.
- **One run per project, not per solution.**
  The tool needs to be told its project or solution, and a worktree root can hold none or several.

## Bounds

- An import that only another build property or an unset conditional symbol needs looks unused, and the build passes without it.
  `gate.unused_imports.leave_paths` is the only protection for such a file.
- A process killed between the removal and its commit leaves the removal uncommitted in the worktree.
- The formatting commit now comes after every gate of `Darn-Write`, its drift gate included.
  `Drift-Verify` captures afresh at each check, so it still judges the formatted tree.

## Tests

`internal/unusedimports` runs the real `dotnet format` over a small project: a removal that is kept, one that is put back, a hub with no build step and a dirty worktree.
These tests skip on a machine without `dotnet`.

## Merge danger

**Door:** two-way
**Blast radius:** loom
