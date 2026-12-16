# Format after the gates pass, and remove unused C# imports there too

## What changes

The format step ran before each verify gate, so an agent fixing a failed gate worked on files rewritten since it read them.
It now runs once a code-writing row's gates have passed and none of its agents will edit again.
A failed gate leaves the files as the agent wrote them,
and the pass carries over to the formatted tree through the formatted-trees record.

- `loomshed.WithFormatStep`, which wrapped the verify gate, is gone.
  `WithFormatStepOnDone` wraps a row that ends `Done`, and the new `WithFormatStepOnFix` wraps a fix row,
  which hands on a finished fix as a budget-exempt `Stuck`.
- An implementer row now runs its guard pass before the format step.

C# hubs also get a step that removes unused `using` directives from the files the branch changed,
just before the formatting.
`gate.format` does not switch it: it has its own key, `gate.unused_imports.remove`, which is off by default,
and `gate.unused_imports.leave_paths` names files it leaves alone.
The new package `internal/unusedimports` holds it, and a language row picks it with the `import_remover` kind.

Closes #474

## Design decisions

- **The command is `dotnet format style <project> --diagnostics IDE0005 --severity hidden --include <files>`.**
  IDE0005 is hidden by default, so `--severity info`, the form the issue proposes,
  removes nothing and still exits 0 unless the repository's `.editorconfig` raises the diagnostic.
  The project is named because a worktree root can hold no project or several.
- **One run of `gate.build`, with no tests, checks a removal.**
  A passing build commits it, and the gate's pass carries over to that commit, so no test runs without the imports.
  A failing one puts the files back and sends the run's parent a note.
  A hub with no `gate.build` removes nothing and sends a note.
- **The build cannot see other configurations.**
  An import needed only under another build property or an unset conditional symbol looks unused,
  so such files belong in `leave_paths`.
- **Shared code moved.**
  `gatecli.BuildWorktree` and `lym gate red-first` now run the build through the same function.
  `sourceformat.Tool` and `sourceformat.CommitRewrite` serve both rewriting steps,
  and `nearestProject` moved to `dotnetimpact.NearestProject`.

## To check by hand

- `TestStepRun` (`internal/unusedimports/step_integration_test.go`):
  confirm that `Step.Build` drives the real `gatecli.BuildWorktree` over a hub's worktree,
  with no stand-in for the module that fills it in production.
- `internal/gateslot/keynames.go` and `internal/gatecli/keynames.go`:
  confirm that `gatecli`'s key constant and the config spec's category map take the `build` key name
  from `gateslot.BuildKey`.
  `internal/gateslot/config.go` still spells `"build"` as a literal elsewhere.
- `internal/sourceformat/format.go` and `internal/unusedimports/remover.go`:
  confirm that the `dotnet` program name is declared once, as `sourceformat.DotnetProgram`.
- `internal/unusedimports/remover.go`: confirm that `--severity hidden` and the project argument are what you want,
  since they differ from the command in the issue.
- The time `dotnet format style` and the added build take on a large solution has not been measured.
  Measure it before turning `gate.unused_imports.remove` on there.
- `Step.Run` in `internal/unusedimports/step.go`: no test covers the case where the build passes
  and putting the other changed files back fails.

## Merge danger

**Door:** two-way
**Blast radius:** gate
