# Go through the energy-state-analyzer study and choose what to take over

`energy-analyzer-followup` · Note · user, dotnet, gate · done

## The step

1. The orch gives a short summary in chat of `docs/research/energy-analyzer-study.md`: the ideas worth taking over, what each gives and costs, and its recommendation.
2. The operator says yes or no to each idea.
3. The orch makes tasks of those with a yes. Ideas for the scribe plugin go to `scr:orch` by mail.
4. The orch updates the report's status and closes this note.

If the study finds nothing worth taking, the orch says so, and the note is closed on the operator's word.

## The choices

1. Lines in scribe's `code-quality` and the C# `numerics` lens on parameters a caller can swap, and on boolean flags.
2. Lines in scribe's `code-quality` on treating a finding: keep the better code, never loosen a rule to pass, keep a long `switch`.
3. .NET's own complexity rule, CA1502, as a build error in a C# repository, and a section on it in `docs/dotnet-hub.md`.
4. A report of functions a change makes too long, measured against the merge base. The report advises to wait until C# runs show the need.
5. Refactoring tasks for the files that change most often and are longest, such as `internal/loomcli/wiring.go` and `internal/battencli/wire.go`.
6. One trial by hand of the tool's `--duplicates` on a C# repository, which downloads and runs an outside program.
